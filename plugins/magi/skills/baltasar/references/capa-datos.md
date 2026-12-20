# Referencia — Capa de datos: viajes, planes, índices y pool

La lección central: **casi siempre «se siente lento» es cantidad de viajes ×
latencia, no el plan de la consulta.** Mide antes de optimizar
(`medicion.md`).
---

## 1. El multiplicador real: RTT × round-trips

Si la app y la DB están en regiones distintas, cada query paga ~50-100ms de RTT.
Una pantalla que dispara 5 endpoints, cada uno con 2 viajes seriales, son ~1s de
piso — y no lo arregla ningún índice. Los dos levers, en orden de impacto:

1. **Colocar app↔DB en la misma región** (o mismo datacenter). Convierte ~99ms en
   1-3ms. Es infra, no código, pero es el mayor multiplicador. Cuando el usuario
   diga "la aplicación está lenta", descarta esto primero: mide el RTT real (un endpoint
   trivial sin DB vs uno con una query simple).
2. **Reducir el número de round-trips** (lo que sí es código, abajo).

**No confundas los workers con el cuello.** Workers en procesos separados con su
propio pool NO contienden con el pool de la aplicación ni bloquean el event loop
(si no hay I/O síncrono en handlers async). «Los workers la ralentizan» casi nunca
se sostiene al leer el código — verifícalo antes de creerlo.

---

## 2. Plegar round-trips redundantes (el fix de mayor retorno)

### Ownership como predicado, no como fetch aparte
```python
# ❌ 2 viajes seriales: uno solo para validar propiedad, otro para los datos
proyecto = await db.get(Proyecto, proyecto_id)       # ~80ms, solo para el check
if proyecto.tenant_id != tenant_id: raise 404
items = await get_tareas(db, proyecto_id)            # ~80ms

# ✅ 1 viaje: el filtro de tenant va en la MISMA query de datos
items = await get_tareas(db, proyecto_id, tenant_id)  # WHERE tenant_id=? AND proyecto_id=?
```
Un recurso ajeno/inexistente devuelve página vacía (no 404) — tradeoff aceptable
que no filtra PII. Índice: `(tenant_id, proyecto_id)`.

### COUNT de paginación en la misma query
```python
# ❌ query de datos + query de COUNT = 2 viajes
# ✅ ventana en la misma query
select(...).add_columns(func.count().over().label("total")).offset(o).limit(n)
```

### Agregados como subquery correlacionada, no como 2ª query
```python
# El "pendientes por proyecto" de una lista: en vez de un 2º SELECT ... GROUP BY,
# una subquery correlacionada en la query principal (−1 round-trip):
pendientes = (select(func.count()).select_from(Tarea)
    .where(Tarea.tenant_id==tenant_id, Tarea.proyecto_id==Proyecto.id,
           Tarea.estado=="pendiente")
    .correlate(Proyecto).scalar_subquery())
q = select(Proyecto, pendientes.label("pendientes")).where(...)
```
Cada fila resuelve un probe indexado (sub-ms server-side) — mucho más barato que
el RTT de un 2º viaje. **Deja una red de seguridad**: si la subquery falla,
degrada a la query plana (la lista es la vista crítica, nunca debe caer).

### CTE reutilizada: marca `MATERIALIZED`
En PostgreSQL una CTE referenciada por VARIOS consumidores **se inlinea y se
reevalúa una vez por consumidor** (desde PG12 esa es la decisión por defecto
cuando se usa más de una vez o no es simple). Un snapshot que calcula una base y
después la agrupa de tres maneras la recorre tres veces.

Medido sobre un panel en producción: **707 ms sin el hint contra 331 ms con él**
— y no por el índice: el plan usaba el mismo en los dos casos.

```sql
with base as materialized (   -- ← una sola pasada, reutilizada por los tres
  select ... from movimientos where fecha between $1 and $2
)
select ... from base group by mes
union all select ... from base group by categoria
union all select ... from base group by cliente;
```
`NOT MATERIALIZED` es el caso contrario: fuerza el inline cuando la CTE es un
filtro simple y quieres que el planificador empuje predicados hacia adentro.

### NO todo se pliega
Si la fila que buscas ES el dato de la respuesta (no un check redundante), no la
elimines. Y **no paralelices queries sobre la MISMA sesión async** — no es
concurrency-safe; usa sesiones separadas o secuencia.

---

## 3. Índices — lo operativo

**El catálogo completo (tipos, prefijo por la izquierda, cubrientes, parciales,
sobre expresión) está en `complejidad-y-escala.md` §5.** Aquí queda lo que es
puramente operativo:

- **Justifica cada índice nuevo.** Toda consulta nueva se apoya en un índice o
  explica por qué no lo necesita.
- **Compuestos con el discriminante al frente** (`(tenant_id, creado_en)`,
  `(tenant_id, estado, creado_en)`): sirven el filtro de aislamiento y el
  orden/filtro secundario a la vez.
- **Antes de borrar uno «sin uso»**, verifica `pg_stat_user_indexes` en
  producción y **durante un ciclo completo**: un índice que sólo usa el cierre
  mensual marca cero durante 29 días.
- **Créalos sin bloquear**: `CREATE INDEX CONCURRENTLY` (fuera de transacción).
  Si falla deja un índice `INVALID` que hay que borrar a mano — compruébalo.
- **No sobre-indexes**: cada índice se paga en cada escritura. En una base
  pequeña los índices son para cuando escale — pero se crean ahora, porque
  crearlos con tráfico encima es mucho más caro.
- **Un índice sólo se usa si las estadísticas son creíbles** (§10).

---

## 4. N+1 y carga de relaciones

- `selectinload` (2 queries, una por la colección) o `joinedload` (1 query con
  JOIN) **conscientemente** según cardinalidad — no por default.
- Nunca dispares una query por fila en un loop. Un agregado por lote (`IN (...)`
  o subquery) en vez de N probes.
- En async SQLAlchemy: lazy-load está prohibido (revienta) — precarga con
  `selectinload`/`options`, o lee del `__dict__` lo ya cargado.

---

## 5. Pool de conexiones y pooler

- **Multi-worker exige transaction pooler** (Supavisor 6543 / PgBouncer
  transaction mode). Session mode limita a `max_connections` de PG (~60) y el
  fallo en pico es abrupto (connect errors). Transaction mode multiplexa miles de
  clientes sobre pocas conexiones reales. Prerequisito de asyncpg bajo transaction
  pooling: `statement_cache_size=0`; sin LISTEN/NOTIFY, advisory locks, temp
  tables ni `SET SESSION` (usa `SET LOCAL`, transaction-scoped).
- **Pools separados** app vs workers (procesos distintos, pools distintos — no
  contienden).
- **Presupuesta las conexiones**: `web_workers × (pool + overflow) + celery_conc
  × (pool + overflow) + beat < límite del pooler`. Recalcula antes de subir
  workers para escalar.
- `pool_pre_ping=True` añade un `SELECT 1` por request (+1 RTT) — en cross-region
  eso es caro; considera `pre_ping=False` + `pool_recycle` corto + un warmer de
  fondo (liveness fuera del hot path).
- **Mantén el pool CALIENTE (N conexiones vivas)**: abrir una conexión nueva cuesta
  handshake TCP + TLS + auth (decenas de ms + RTT). Con `pool_size=N` el pool
  conserva N conexiones abiertas y reutilizables → la request no paga el arranque
  en frío; esa es la "agilidad" del pool. Dimensiona `pool_size` al p95 de
  concurrencia real (ni gigante —cada conexión ocupa recursos en el pooler— ni tan
  chico que la request espere una libre). Un `pool_recycle` por debajo del timeout
  del pooler recicla antes de que este mate la conexión; un warmer de fondo que
  hace `SELECT 1` cada X s mantiene vivas las N y detecta caídas SIN pagar
  `pre_ping` por request. Bajo transaction pooling, `pool_size` es cuántas
  conexiones *cliente* multiplexas (no las reales a PG — esas las gestiona el
  pooler): mantenerlas calientes evita el coste de reconexión al pooler en cada pico.

---

## 6. Agrega en SQL — el mayor retorno que existe en pantallas de resumen

Una pantalla que muestra totales **no** se construye trayendo las filas y
sumándolas arriba. Medido sobre un panel en producción (~28 000 filas):

```
antes:   4 llamadas · ~13,6 MB de payload · >1 s
después: 1 llamada  ·  ~2,1 KB             · ~310 ms
la base: 31 ms en los dos casos
```

La base **nunca** fue el cuello. El cable lo era. Y de paso, el conjunto de datos
completo viajaba dentro de la respuesta —legible con las herramientas del
navegador— aunque la pantalla sólo dibujara tres números.

```sql
-- Una función que devuelve el árbol entero de la pantalla
create or replace function public.resumen(p_mes text) returns jsonb ...
```

> **Para añadir un indicador, añade una clave a la función. No traigas una lista
> para reducirla en la vista.**

Y esa función es además el único sitio donde las reglas quedan escritas una vez:
qué se cuenta, qué se excluye, a qué tasa se convierte. Si cada pantalla lo
decide por su cuenta, dos pantallas dan cifras distintas y ninguna es
obviamente la equivocada.

**El matiz:** el detalle SÍ necesita filas. Cuando el usuario hace clic en una
porción del gráfico para ver qué la compone, eso es una segunda llamada, bajo
demanda y ya filtrada — no la lista completa cargada por si acaso.

---

## 7. Cuánto pesa lo que devuelves

- **Devuelve las columnas que se usan**, no `select *` por comodidad. Una columna
  de texto larga en un listado multiplica el payload por diez sin que nadie lo
  note.
- **Pagina siempre lo que puede crecer.** Un listado sin techo funciona con 50
  filas y muere con 50.000, y el día que muere ya es tarde.
- **Un JSON anidado que repite el mismo objeto en cada fila** (el cliente
  completo dentro de cada movimiento) se normaliza: la lista de entidades una
  vez, y las filas con su identificador.
- **Comprime** (`gzip`/`brotli`) en el proxy. Es una línea de configuración y
  suele valer más que una semana de ajustes.

---

## 8. Diagnóstico: dos trampas de los motores que publican HTTP

- **Una columna que falta tumba la consulta ENTERA.** PostgREST no devuelve las
  demás: no devuelve nada. Una migración sin aplicar se ve exactamente igual que
  un servicio caído, y el error no dice cuál es la columna. Si añades una columna
  al `select` de un servicio, **esa migración es un requisito de despliegue**, no
  una mejora. Para diagnosticar, compara la lista de columnas del código contra
  `information_schema.columns`, una por una.
- **Los permisos se comprueban contra el catálogo, nunca llamando.** Una función
  `SECURITY INVOKER` falla por dentro con el mismo código que un permiso denegado,
  así que una función abierta se lee como cerrada. (El detalle de seguridad está
  en la skill `gaspar`, `baas-y-datos.md`.)

---

## 9. Transacciones, bloqueos y concurrencia

La corrección bajo concurrencia es un problema de rendimiento disfrazado: casi
todas las soluciones «seguras» que se improvisan serializan la base.

### Niveles de aislamiento — qué te protege de qué

| Nivel | Evita | Sigue permitiendo |
|---|---|---|
| **Read Committed** (por defecto en Postgres) | Lecturas sucias | Lectura no repetible, lectura fantasma, **actualización perdida** |
| **Repeatable Read** | Lo anterior + lectura no repetible | Anomalías de serialización (falla con error, no corrompe) |
| **Serializable** | Todo | Nada — pero **puede abortar transacciones**, y hay que reintentar |

**La consecuencia práctica que casi nadie tiene en cuenta:** en Read Committed, un
`SELECT` seguido de un `UPDATE` basado en lo leído **pierde escrituras** si otra
transacción escribe en medio. Es el patrón «leer saldo, restar, guardar».

```sql
-- ❌ actualización perdida: dos transacciones leen 100, ambas guardan 90
select saldo from cuentas where id = $1;         -- 100
update cuentas set saldo = 90 where id = $1;

-- ✅ atómico: la base calcula sobre el valor actual
update cuentas set saldo = saldo - 10 where id = $1 and saldo >= 10
returning saldo;                                  -- 0 filas = no había fondos

-- ✅ o bloqueo explícito cuando hace falta leer antes de decidir
select saldo from cuentas where id = $1 for update;
```

### Bloqueos: las reglas que evitan los interbloqueos
- **Toma los bloqueos siempre en el mismo orden** (por ejemplo, por `id`
  ascendente). Los interbloqueos vienen casi siempre de dos caminos que bloquean
  las mismas filas en orden distinto.
- **Transacciones cortas.** Una transacción abierta mientras se llama a una API
  externa mantiene bloqueos durante toda la latencia de un tercero. **Nunca hagas
  I/O externo dentro de una transacción.**
- **`SELECT ... FOR UPDATE SKIP LOCKED`** es el patrón correcto para consumir una
  cola desde la base: cada worker toma filas distintas sin esperarse.
- **`NOWAIT`** cuando prefieres fallar rápido a encolarte.
- **Bloqueos consultivos (`pg_advisory_lock`)** para serializar una sección
  crítica entre procesos sin bloquear filas — es lo que sustituye a un booleano en
  memoria cuando escalas a varias réplicas.

### Reintentos
Con `Serializable` o con bloqueos, una transacción **puede abortar legítimamente**.
El código que las usa necesita reintento con backoff, y la operación tiene que ser
idempotente para que reintentar sea seguro.

---

## 10. Mantenimiento: estadísticas, vacuum e hinchazón

Es la parte que no se ve y que explica la mitad de las degradaciones «sin causa».

- **`ANALYZE`**: sin estadísticas frescas, el planificador elige con información
  falsa y produce el `Nested Loop` catastrófico. Tras una carga masiva o una
  migración, **corre `ANALYZE` explícitamente** — no esperes al autovacuum.
- **`VACUUM`**: Postgres no borra al borrar; marca. Las filas muertas ocupan
  espacio y ensucian los escaneos. Con muchas actualizaciones, el autovacuum
  configurado por defecto **se queda corto** en las tablas calientes: bájale el
  umbral a esa tabla en concreto.
  ```sql
  alter table eventos set (autovacuum_vacuum_scale_factor = 0.02);
  ```
- **Hinchazón (bloat)**: una tabla o índice que ocupa mucho más de lo que sus
  datos justifican hace más lento todo lo que la toca. Se mide y se corrige con
  `REINDEX CONCURRENTLY` o reescritura.
- **Transacciones abiertas largas bloquean el vacuum de TODA la base.** Una sesión
  olvidada `idle in transaction` es una causa habitual de hinchazón masiva:
  ```sql
  select pid, state, now()-xact_start as duracion, query
    from pg_stat_activity where state <> 'idle' order by 3 desc nulls last limit 10;
  ```
  Pon `idle_in_transaction_session_timeout` y duérmete tranquilo.
- **Estadísticas extendidas** cuando dos columnas están correlacionadas (`país` y
  `ciudad`): el planificador supone independencia y subestima brutalmente.
  ```sql
  create statistics s_ciudad (dependencies) on pais, ciudad from direcciones;
  ```

### PostgreSQL 17/18: cambios con impacto directo en latencia y mantenimiento
- **`VACUUM` TidStore (PG 17):** nueva estructura de memoria (hasta 20× menos RAM)
  que **elimina el techo histórico de 1 GB** (`maintenance_work_mem`) en limpiezas
  de tablas grandes con mucho churn.
- **Async I/O + `io_method` (PG 18):** lecturas asíncronas (`io_uring` en Linux o
  `worker` en contenedores restringidos; observable vía `pg_aios`) para `Seq Scan`,
  `Bitmap Heap Scan` y `VACUUM` (hasta 3× en cargas limitadas por I/O).
- **B-tree Skip Scan (PG 18):** aprovecha índices compuestos `(a, b)` aunque la
  consulta omita la columna líder `a` cuando ésta tiene **baja cardinalidad**.
  Matiza la regla de prefijo izquierdo, sin destruirla para líderes de alta
  cardinalidad ni para patrones igualdad→rango.
- **`OLD`/`NEW` en `RETURNING` (PG 18):** devuelve ambos estados en una sola
  sentencia atómica (ahorra **1 RTT** frente a `SELECT` previo o CTE).
- ***Eager-freeze* vacuum (PG 18):** `vacuum_max_eager_freeze_failure_rate` congela
  proactivamente páginas *all-visible* en `VACUUM` normales, suavizando picos p99 de
  los *aggressive vacuum* anti-wraparound.

---

## 11. Particionado y retención — el tamaño que no crece

Una tabla que crece para siempre acaba dominando el coste de todo. Antes de
optimizar consultas sobre 500 millones de filas, pregunta **cuántas de esas filas
tienen que estar ahí**.

- **Particionado por rango de fecha** para series temporales y bitácoras: las
  consultas recientes tocan una partición, y **borrar el pasado es `DROP TABLE`**
  (instantáneo) en vez de un `DELETE` masivo que hincha la tabla.
- **El poder está en la poda**: sólo funciona si la consulta filtra por la clave
  de partición. Si tus consultas no la llevan, el particionado no ayuda.
- **Política de retención escrita**: qué se guarda, cuánto, y qué se hace después
  (archivar en frío, agregar y borrar el detalle). Sin política, la respuesta por
  defecto es «todo, para siempre», que nadie decidió.
- **Archivado por niveles**: el detalle reciente en caliente, el histórico agregado
  en tablas de resumen. La mayoría de las preguntas sobre el pasado son
  agregadas.

---

## 12. Réplicas de lectura — y la trampa del retraso

Mandar las lecturas a una réplica descarga la primaria, pero introduce
**consistencia eventual dentro de tu propia aplicación**:

- **«Escribo y no lo veo».** El usuario guarda, la lectura va a la réplica, la
  réplica todavía no lo tiene. Es el mismo síntoma que una caché mal invalidada.
- **La regla:** después de escribir, **lee de la primaria** durante la ventana de
  esa sesión (o hasta confirmar que la réplica alcanzó ese punto). Es la
  garantía de «lee lo que escribiste», y hay que implementarla a propósito.
- **Manda a réplica lo que tolera retraso**: informes, exportaciones, búsquedas,
  paneles. Nunca el camino de confirmación de una operación.
- **Vigila el retraso de replicación** y ten un comportamiento definido cuando se
  dispara: degradar a primaria, o avisar. Un retraso silencioso de minutos es
  indistinguible de datos corruptos desde fuera.

---

## 13. El esquema también decide el rendimiento

Decisiones de modelado con consecuencias medibles:

- **Tipos ajustados.** `text` está bien en Postgres (no cuesta más que `varchar`),
  pero un `uuid` guardado como texto ocupa el doble y compara más lento. Las
  fechas, `timestamptz` — **nunca** texto: rompe el orden y los índices.
- **`numeric` para dinero, siempre.** `float` acumula error y produce descuadres
  reales; el coste de `numeric` es irrelevante comparado con un saldo mal
  calculado.
- **Anchura de fila y `TOAST`.** Una columna de texto enorme en una tabla que se
  escanea a menudo la hace más lenta para todos. Sácala a una tabla aparte si la
  fila se lee mucho más de lo que se lee ese campo.
- **`jsonb` es una herramienta, no un esquema.** Correcto para atributos variables
  y cargas de terceros. Incorrecto para lo que se filtra, se ordena, se agrega o
  necesita constraints — ahí las columnas ganan por goleada. Y si filtras dentro
  del JSON, necesita un índice GIN o es un escaneo.
- **Claves**: `uuid` v4 aleatoria fragmenta el índice al insertar (cada inserción
  cae en una hoja distinta). Un identificador **ordenado en el tiempo** (UUIDv7,
  ULID, o `bigint` de secuencia) mantiene la localidad y hace las inserciones y
  los rangos mucho más baratos. Si expones el identificador y no quieres revelar
  volumen, expón uno público distinto del interno.
- **`NULL` no es «vacío»**: cambia el resultado de las comparaciones y de los
  agregados. Decide qué significa cada columna nula, o ponla `NOT NULL` con
  defecto.

### Búsqueda vectorial e híbrida (RAG en PostgreSQL)
- **Default <10 M vectores:** **`pgvector` HNSW + `hnsw.iterative_scan`** (v0.8.0+)
  en lugar de `ivfflat` (que sufre *overfiltering* y devuelve menos de `LIMIT k`
  filas con `WHERE tenant_id = ?`). Dimensiona RAM para que el grafo HNSW resida
  en memoria.
- **Búsqueda híbrida (denso + léxico) con RRF:** combina top-N vectorial y top-N
  léxico mediante *Reciprocal Rank Fusion*: `1 / (k + rank)` (`k = 60`), directo en
  SQL con CTEs, sin normalizar escalas incompatibles.
- **Escala >10–50 M vectores / límite de RAM:** evalúa **`pgvectorscale`
  (StreamingDiskANN, licencia PostgreSQL)** para servir desde NVMe y recortar RAM.
- **Alerta legal BM25:** **ParadeDB `pg_search` es AGPL-3.0**. Valida compatibilidad
  comercial antes de empaquetarlo o quédate con `tsvector` + `pg_trgm` nativos.

---

## 14. Antes de dar por buena una optimización de esta capa

- [ ] Se midió el plan real (`explain analyze`), no el estimado.
- [ ] Se comprobó si el tiempo estaba en la base o en el viaje (`SELECT 1`).
- [ ] Ninguna consulta hace un viaje sólo para comprobar propiedad.
- [ ] Ninguna CTE reutilizada se está reevaluando.
- [ ] Ningún listado devuelve filas que la pantalla no muestra.
- [ ] Cada índice nuevo cambió el plan, y se verificó que se usa.
- [ ] Las estimaciones del plan se parecen a las filas reales (`ANALYZE` al día).
- [ ] Ninguna transacción hace I/O externo con bloqueos tomados.
- [ ] Ninguna lectura-modificación-escritura depende de que nadie escriba en medio.
- [ ] Las tablas que crecen sin techo tienen política de retención o particionado.
- [ ] Si hay réplicas, «lee lo que escribiste» está resuelto a propósito.
- [ ] El presupuesto de conexiones sigue cuadrando tras el cambio.
