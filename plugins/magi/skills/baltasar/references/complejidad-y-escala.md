# Referencia — Complejidad y escala: cómo se acerca una plataforma a O(1)

La pregunta que ordena todo este documento:

> **¿De qué orden crece esta operación cuando los datos crecen?**

Una plataforma «rápida» que es O(n) en su camino principal no es rápida: es
**joven**. Funciona con los datos de hoy y se degrada sola, sin que nadie cambie
una línea. Una plataforma que es O(1) o O(log n) donde importa mantiene su
latencia mientras el negocio crece — que es la única definición de escalar que
significa algo.

**O(1) no quiere decir «instantáneo». Quiere decir «el mismo coste con 10 filas
que con 10 millones».** Es una propiedad de la forma del algoritmo, no del reloj.

---

## 1. La tabla de órdenes, en términos de plataforma

| Orden | Qué es en la práctica | Ejemplos |
|---|---|---|
| **O(1)** | Coste fijo. El tamaño de los datos no aparece | Lectura por clave primaria en caché, `GET` de Redis, contador materializado, CDN hit |
| **O(log n)** | Prácticamente O(1) hasta escalas enormes | Búsqueda por índice B-tree, paginación por cursor |
| **O(k)** | Fijo por *página*, no por tabla — el objetivo realista | Traer 50 filas por índice, sea la tabla de 1 K o de 100 M |
| **O(n)** | Crece con TODOS los datos. La bomba de relojería | `Seq Scan`, `COUNT(*)` exacto, `LIKE '%x%'`, traer una lista completa al cliente |
| **O(n log n)** | Ordenar sin índice que ya dé el orden | `ORDER BY` sobre una expresión calculada |
| **O(n·m)** | Producto. Explota antes de que te des cuenta | N+1, un `JOIN` sin índice, un bucle con búsqueda lineal dentro |
| **O(n²)** | Muerte súbita | `array.find()` dentro de un `array.map()` sobre la misma colección |

**La regla de lectura:** si en el camino caliente aparece una operación cuyo coste
depende del **total** de filas y no del **tamaño de la respuesta**, ahí está tu
límite de escala. Ponle nombre y fecha.

---

## 2. Las cinco palancas para bajar el orden

Sólo hay cinco maneras de convertir O(n) en algo mejor. Todo lo demás son
variantes:

| Palanca | Qué hace | Coste que pagas |
|---|---|---|
| **Indexar** | Convierte «recorrer todo» en «saltar directo» | Escrituras más lentas, espacio |
| **Acotar** | Nunca pidas todo: página, rango, límite | Diseño de API y de UI |
| **Precalcular** | Haz el trabajo antes, en escritura | Complejidad de invalidación, datos derivados |
| **Cachear** | Recuerda el resultado | Caducidad, invalidación, memoria |
| **Particionar** | Divide el problema en trozos independientes | Complejidad operativa, consultas cruzadas |

**Y hay una sexta que no baja el orden pero suele importar más:** *eliminar el
viaje*. Dos operaciones O(1) separadas por una red de 100 ms cuestan más que una
O(log n) local. La complejidad manda a escala; la latencia manda hoy.

---

## 3. Paginación — el caso más rentable de toda esta referencia

Es la operación más repetida de cualquier plataforma y casi siempre está escrita
en su versión O(n).

### `OFFSET` es lineal en la profundidad

```sql
-- ❌ para llegar a la página 2000, el motor GENERA Y DESCARTA 100 000 filas
select * from movimientos order by creado_en desc limit 50 offset 100000;
```

`OFFSET` no salta: cuenta. La página 1 es instantánea y la página 2000 tarda
segundos — por eso el bug «nadie se queja» hasta que alguien pagina hondo o un
bot recorre el listado entero. Y tiene un segundo defecto: **si se insertan filas
mientras alguien pagina, las filas se repiten o se saltan**, porque la ventana se
desplaza.

### Paginación por clave (keyset / cursor) — O(log n), constante en profundidad

```sql
-- ✅ la página 2000 cuesta lo mismo que la 1: el índice salta directo
select * from movimientos
 where (creado_en, id) < ($ultimo_creado_en, $ultimo_id)   -- comparación de tupla
 order by creado_en desc, id desc
 limit 50;
```

Tres detalles que la hacen funcionar:

- **El orden debe ser total y estable.** `creado_en` sola no basta: si dos filas
  comparten instante, el corte es ambiguo y se pierden filas. Añade un
  desempate único (`id`) y **compara la tupla completa**, no columna por columna.
- **El índice tiene que ser el mismo que el orden**: `(creado_en desc, id desc)`.
- **El cursor se codifica opaco** (base64 de la tupla, o firmado). Un cursor que
  el cliente puede fabricar es un parámetro de consulta más — valídalo.

| | `OFFSET` | Keyset |
|---|---|---|
| Coste en profundidad | O(offset) | O(log n) |
| Estable ante inserciones | No | Sí |
| Saltar a la página N | Sí | No (sólo siguiente/anterior) |
| Ordenar por columna arbitraria | Sí | Sólo si hay índice para ese orden |

**Cuándo `OFFSET` está bien:** listados que nadie pagina hondo, con un techo duro
(`offset` máximo) y datos que no se insertan mientras se navega. Ponle el techo:
es una línea y evita que un bot recorra 10 000 páginas.

### El `COUNT(*)` exacto es O(n) y casi nadie lo necesita

Un total exacto obliga al motor a contar todas las filas que cumplen el filtro —
la misma tabla que estabas evitando recorrer.

```sql
-- Estimación instantánea del planificador (suficiente para "~12 400 resultados")
select reltuples::bigint from pg_class where relname = 'movimientos';
-- Estimación del filtro concreto, sin ejecutar
explain (format json) select 1 from movimientos where estado='abierto';
```

Alternativas, en orden de preferencia:
1. **No mostrar el total.** «Siguiente / anterior» no lo necesita.
2. **Contar hasta un techo**: `select count(*) from (select 1 … limit 1001) t` →
   «1000+ resultados». Coste acotado.
3. **Estimar** con el planificador cuando la cifra es informativa.
4. **Contador materializado** si el total es parte del producto (§6).

---

## 4. Joins — qué cuesta cada uno y cuándo explota

El planificador elige entre tres algoritmos. Saber cuál eligió y por qué es la
mitad del trabajo de leer un plan.

| Algoritmo | Coste | Cuándo lo elige | Cuándo va mal |
|---|---|---|---|
| **Nested Loop** | O(n · log m) con índice; O(n·m) sin él | Lado externo pequeño, índice en el interno | El externo resultó ser grande → cuadrático |
| **Hash Join** | O(n + m), memoria para la tabla hash | Conjuntos medianos/grandes, igualdad | La tabla hash no cabe → vuelca a disco |
| **Merge Join** | O(n log n + m log m) | Ambos lados ya ordenados por la clave | Obliga a ordenar dos conjuntos grandes |

Lo que importa en la práctica:

- **Un `Nested Loop` con una estimación equivocada es el desastre clásico.** El
  planificador creía 10 filas en el lado externo, había 100 000, y cada una hace
  una búsqueda. En el plan se ve como `rows=10` estimadas contra
  `actual rows=100000`. **La causa casi siempre son estadísticas viejas
  (`ANALYZE`) o una correlación entre columnas que el planificador no conoce.**
- **La explosión de filas por multiplicidad.** Unir dos tablas hijas al mismo
  padre (`pedidos ⋈ líneas ⋈ pagos`) multiplica: 1 pedido × 5 líneas × 3 pagos =
  15 filas, y cualquier `SUM` sobre eso cuenta de más. La señal es un total que
  «casi cuadra» pero es demasiado grande. **Solución:** agrega cada rama por
  separado (subconsulta o `LATERAL`) y únelas ya agregadas.
- **`LATERAL` es la herramienta para «los N últimos de cada»** — un problema que
  sin él se resuelve con una función ventana sobre toda la tabla:
  ```sql
  select c.id, u.*
    from clientes c
    cross join lateral (
      select * from pedidos p where p.cliente_id = c.id
       order by p.creado_en desc limit 3      -- ← 3 por cliente, por índice
    ) u;
  ```
- **Menos joins no es siempre mejor.** Denormalizar para evitar un join que ya
  resuelve un índice sólo añade un dato que se puede desincronizar. Denormaliza
  cuando el join **está medido** como el problema, no por estética.

---

## 5. Índices — el catálogo, y cómo se eligen

### Los tipos, y para qué sirve cada uno

| Tipo | Sirve para | No sirve para |
|---|---|---|
| **B-tree** (por defecto) | `=`, `<`, `>`, `BETWEEN`, `ORDER BY`, prefijo `LIKE 'abc%'` | Búsqueda dentro del texto |
| **GIN** | `jsonb`, arrays, texto completo, trigramas (`LIKE '%x%'`) | Rangos numéricos |
| **GiST** | Geometría, rangos, vecinos más próximos | Igualdad exacta simple |
| **BRIN** | Tablas enormes **físicamente ordenadas** (series temporales). Diminuto | Datos desordenados |
| **Hash** | Sólo `=`, algo más compacto | Todo lo demás |

### Las reglas que deciden si un índice se usa

- **Prefijo por la izquierda.** Un índice `(a, b, c)` sirve para filtrar por `a`,
  por `(a,b)` y por `(a,b,c)` — **no** para filtrar sólo por `b`. Por eso el
  orden de las columnas es una decisión, no un detalle.
- **Igualdad primero, rango después.** En `(tenant_id, creado_en)` con
  `tenant_id = ? and creado_en > ?`, el índice sirve entero. Al revés, el rango
  corta la utilidad de lo que venga detrás.
- **El orden del índice puede dar el `ORDER BY` gratis** — y evitar un `Sort`,
  que es O(n log n) y a menudo el nodo más caro del plan.
- **Una función sobre la columna anula el índice:** `where lower(email) = ?` no
  usa el índice de `email`. O indexas la expresión
  (`create index on usuarios (lower(email))`) o normalizas al escribir.
- **Índice parcial** cuando la consulta siempre lleva la misma condición: más
  pequeño, más rápido, y más barato de mantener.
  ```sql
  create index on tareas (creado_en) where estado = 'pendiente';
  ```
- **Índice cubriente (`INCLUDE`)** para lograr un **index-only scan**: si todas
  las columnas que la consulta necesita están en el índice, el motor no toca la
  tabla. Es de las mayores ganancias que existen en lecturas frecuentes.
  ```sql
  create index on pedidos (cliente_id) include (total, creado_en);
  ```
- **Índice único = constraint.** Si algo no puede repetirse, el índice único es
  la única garantía real; comprobarlo en el código es una carrera.

### El coste que se paga
Cada índice se actualiza en cada `INSERT`/`UPDATE`/`DELETE` y ocupa espacio.
**Un índice que no cambia el plan es coste puro.** Y demasiados índices sobre una
tabla caliente convierten las escrituras en el nuevo cuello.

```sql
-- Los que nadie usa
select relname, indexrelname, idx_scan, pg_size_pretty(pg_relation_size(indexrelid))
  from pg_stat_user_indexes where idx_scan = 0 order by pg_relation_size(indexrelid) desc;
```

**Antes de borrar uno «sin uso», confírmalo en producción y durante un ciclo
completo** (un índice que sólo usa el cierre mensual marca cero durante 29 días).

---

## 6. Precalcular: mover el coste de la lectura a la escritura

La técnica que más veces convierte O(n) en O(1), y la que más disciplina exige.

### Contadores y totales materializados
Un `COUNT`/`SUM` que se pide en cada carga y cambia poco se guarda como columna y
se mantiene con un trigger o en la misma transacción que escribe.

- **Se actualiza en la misma transacción que el hecho.** Si no, se desincroniza.
- **Necesita un recálculo de reconciliación** periódico, y que la diferencia se
  registre: un contador que se desvía en silencio es peor que contar.
- **Ojo con la contención**: si todas las escrituras incrementan la misma fila,
  esa fila es un cuello de serialización. La solución estándar es
  **sharding del contador** (N filas, se suman al leer) o agregación por lotes.

### Vistas materializadas
Para agregaciones caras que toleran minutos de retraso.

- `REFRESH MATERIALIZED VIEW CONCURRENTLY` no bloquea lectores, pero **exige un
  índice único** y es más lento.
- Deja escrito **cuándo se refresca y qué antigüedad puede tener**: una vista
  materializada sin política de refresco es un dato viejo que nadie sabe que es
  viejo.
- **Cuándo dar el salto a *read-model* CQRS (Patrón Nubank Engineering, ene 2026):**
  solo cuando se mida dolor real en **P90/P99** (p. ej. contadores de inbox por
  webhooks, agregados pesados PG + Valkey o integraciones externas lentas), con
  fallback síncrono controlado. En CRUDs normales sobre PG 17/18, quédate en la
  optimización táctica de `capa-backend.md` §2.

### Fan-out: escribir para muchos, o leer para uno
La decisión clásica de cualquier bandeja, muro o feed:

| | Fan-out on write | Fan-out on read |
|---|---|---|
| Cómo | Al publicar, se escribe en la bandeja de cada destinatario | Al abrir, se consulta a quién sigue y se mezcla |
| Lectura | **O(k)** — trivial | O(seguidos × filas) |
| Escritura | O(destinatarios) — cara con muchos | O(1) |
| Va mal cuando | Alguien tiene millones de destinatarios | Alguien sigue a miles |

La respuesta madura suele ser **híbrida**: fan-out on write para el caso normal,
on read para las cuentas con audiencia enorme. Y decirlo en el código, porque es
la clase de decisión que se olvida y luego nadie entiende el híbrido.

---

## 7. Búsqueda: dónde se esconde el O(n)

- **`LIKE '%texto%'` es un escaneo completo, siempre.** El comodín inicial impide
  usar el B-tree.
- **Prefijo (`LIKE 'texto%'`) sí usa índice** — con la salvedad de la
  intercalación: puede hacer falta `text_pattern_ops`.
- **Para buscar dentro:** índice de trigramas (`pg_trgm` + GIN) para
  «contiene/parecido», o **texto completo** (`tsvector` + GIN) para buscar
  palabras. Son herramientas distintas: trigramas tolera erratas, texto completo
  entiende lexemas y relevancia.
- **Y cuando la búsqueda es el producto**, no la base: un motor dedicado. La señal
  para migrar es necesitar relevancia, facetas o sinónimos, no el volumen.
- **Búsqueda mientras se escribe**: debounce + cancelación de la petición
  anterior. Sin eso, cada tecla es una consulta y el servidor trabaja para
  resultados que nadie verá.

---

## 8. El código de aplicación también tiene orden

El O(n²) más común de todos no está en la base:

```ts
// ❌ O(n · m): find() recorre el array entero por cada elemento
const filas = pedidos.map(p => ({ ...p, cliente: clientes.find(c => c.id === p.clienteId) }));

// ✅ O(n + m): un índice en memoria y búsquedas O(1)
const porId = new Map(clientes.map(c => [c.id, c]));
const filas = pedidos.map(p => ({ ...p, cliente: porId.get(p.clienteId) }));
```

Con 100 elementos no se nota. Con 5 000 son 25 millones de comparaciones en el
hilo principal, y la pestaña se congela.

Otros que aparecen siempre:
- **Concatenar en un bucle** (`array = [...array, x]`) es O(n²). Usa `push`.
- **Recalcular dentro del bucle** lo que no cambia.
- **`includes` sobre un array** donde debería haber un `Set`.
- **Ordenar dentro de un render** en vez de una vez, memoizado.

---

## 9. Lo que nunca va a ser O(1), y cómo se acota

Algunas operaciones son intrínsecamente lineales. La estrategia no es
optimizarlas: es **sacarlas del camino caliente**.

| Operación | Estrategia |
|---|---|
| Exportar / informe completo | Trabajo en segundo plano + descarga cuando esté |
| Recalcular todo | Por lotes, con progreso y reanudable |
| Migración de datos masiva | En lotes acotados, idempotente, con marcador de avance |
| Agregación histórica profunda | Precalculada por período (tablas de resumen) |
| Búsqueda sin índice sobre todo | Acotar por fecha/tenant primero, o motor dedicado |

**El patrón general: acota siempre por algo.** Un endpoint sin `LIMIT` ni rango
obligatorio es una operación O(n) esperando a que la tabla crezca.

---

## 10. La prueba de escala: multiplica los datos, no la paciencia

Un banco de pruebas con 200 filas dice **nada**: todo es instantáneo y todos los
planes eligen `Seq Scan` porque es correcto a ese tamaño.

**Genera 10× y 100× los datos de producción y vuelve a medir.** Lo que crece
linealmente se delata solo:

```sql
insert into movimientos (…)
select … from generate_series(1, 1000000);
analyze movimientos;    -- ← imprescindible: sin estadísticas, el plan es ficción
```

Después mide la misma operación a 1×, 10× y 100×. Si el tiempo se multiplica por
10 cuando los datos se multiplican por 10, **es O(n) y tienes una fecha de
caducidad**, no un problema de hoy. Escríbela en el informe.

---

## 11. Checklist de complejidad

- [ ] Ningún endpoint devuelve una colección sin límite ni rango obligatorio.
- [ ] La paginación profunda usa cursor, o `OFFSET` tiene un techo explícito.
- [ ] Ningún total exacto se calcula en el camino caliente sin necesitarlo.
- [ ] Cada filtro frecuente se apoya en un índice, y se comprobó que lo usa.
- [ ] Ningún `ORDER BY` caliente provoca un `Sort` sobre un conjunto grande.
- [ ] Ninguna búsqueda por «contiene» recorre la tabla.
- [ ] Ningún bucle de aplicación busca linealmente dentro de otro bucle.
- [ ] Los agregados caros están precalculados, con su política de refresco escrita.
- [ ] Lo intrínsecamente lineal está fuera de la petición.
- [ ] Se midió a 10× los datos actuales, no sólo con los de hoy.
