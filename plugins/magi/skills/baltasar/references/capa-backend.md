# Referencia — Capa de backend: caché, carga, terceros y trabajo diferido

El backend decide qué trabajo se hace, cuándo, y cuántas veces. Casi toda su
latencia es trabajo que no hacía falta hacer en ese momento.

El orden de las secciones es deliberado: **primero qué NO se cachea**, porque es
el error que más caro sale — más que cualquier milisegundo que la caché gane.

---

## 1. Redis y cache — qué sí y qué no

### Qué cachear
Datos **caros de computar, estables y reutilizables**:
- Analítica/dashboards (buckets por hora, cambian despacio) — TTL 30-120s.
- Catálogos casi-inmutables (monedas, categorías, idiomas) — TTL largo.
- Config global (tabla chica de cambio raro) — TTL ~300s.
- El **user de auth** (role/tenant/is_active) — TTL corto (60s), es el más leído.

### Qué NO cachear (crítico)
- **Listas vivas**: un listado ordenado por última actividad con contadores en
  vivo — el orden y los contadores cambian con cada evento. Cachearlo muestra
  orden/contadores stale. La frescura ES la feature.
- **Detalle con estado en vivo** (una sesión activa, un documento en edición).
- Regla: si el usuario espera ver el cambio "al instante", no lo caches; optimiza
  reduciendo round-trips, no añadiendo staleness.

### Cache-aside correcto
```python
async def get_config_map(db):
    cached = await redis.cache_get_json(KEY)     # distingue {} (hit vacío) de None (miss)
    if cached is not None: return cached
    data = await db.execute(...)                 # miss → DB
    await redis.cache_set_json(KEY, data, ttl)
    return data
```
- **Invalida DESPUÉS del commit**, nunca antes: invalidar antes abre una race
  donde otra request repuebla el cache con el valor viejo justo antes de que el
  commit asiente.
- Best-effort: si Redis está caído, lee de DB sin romper.

### Invalidar el cache de auth al cambiar privilegios (bug de seguridad clásico)
Si `get_current_user` cachea el user 60s y en HIT lo reconstruye SIN tocar la DB,
un cambio de privilegio (rol, `is_active=false`, desactivar tenant) queda **stale
hasta el TTL** → el user sigue con acceso completo hasta 60s después de un
disable. **Toda ruta que cambia privilegios DEBE invalidar el auth-cache**
(revocar el refresh token NO basta — eso solo impide RENOVAR, no el access token
vigente ni la entrada cacheada).

### Cobertura de invalidación
Toda entrada cacheada con **fuente mutable** necesita invalidación explícita o
write-through re-seed en TODAS las rutas que mutan la fuente. Audita: por cada
`cache_set`, ¿hay un `cache_delete` en cada writer? El único cache sin
invalidación aceptable es el de datos inmutables.

### Redis más allá del cache (en qué situaciones)
Redis no es solo cache. Úsalo cuando necesitas estado **compartido, efímero y
rápido** entre procesos/workers:
- **Contadores de rate-limit / anti-flood**: `INCR` + `EXPIRE` (ventana fija o
  deslizante). Atómico y compartido entre workers (un contador en memoria de
  proceso no sirve con multi-worker).
- **Dedup / idempotencia de webhooks**: `SET <event_id> 1 NX EX <ttl>` → si
  devuelve nil, ya se procesó (idempotencia de webhooks, §9).
- **Estado efímero de tiempo real**: metadata de sesiones activas, presencia,
  señales de "en curso", tickets de conexión — todo con TTL para que se
  auto-limpie. OJO: solo METADATA serializable; los recursos vivos (sockets,
  conexiones de tiempo real, tareas en curso) viven en memoria del proceso, NUNCA
  en Redis (§10).
- **Locks distribuidos**: `SET <key> <token> NX PX <ttl>` para serializar una
  sección crítica entre workers (libera comparando el token). Redlock solo si de
  verdad lo necesitas; casi siempre basta el lock simple con TTL.
- **Pub/Sub y colas ligeras**: fan-out de eventos entre workers, o una cola simple
  (`LPUSH`/`BRPOP`) cuando montar Celery es demasiado.
- **Qué NO**: no es tu base de datos primaria (durabilidad limitada aun con AOF);
  no pongas ahí la fuente de verdad de negocio. Es la capa caliente y efímera, no
  el registro.

### `Valkey` 8 / 9.x — estándar de infraestructura y planificación
- **Coolify v4 / Hetzner:** usa `valkey/valkey:9.1.5-alpine` o `9.2.2-alpine`
  (siempre parche ≥ 9-dic-2026, licencia `BSD-3-Clause`) con volumen persistente
  montado en `/data`.
- **Compatibilidad:** `ioredis` funciona como *drop-in* sin cambios de código.
- **Tuning de throughput y p99:** en cargas de caché, rate-limit y pub-sub,
  habilita **4–8 `io-threads`** (+35–40 % de throughput y menor latencia p99).
- **Cloud administrado:** prefiere **AWS ElastiCache for Valkey** o **GCP
  Memorystore for Valkey**.
- **Aislamiento para colas BullMQ:** mantén una **instancia dedicada** con
  `maxmemory-policy noeviction`, separada de la instancia de caché
  (`allkeys-lru`). Recuerda que los scripts Lua de BullMQ siguen ejecutándose en
  **single-thread**, por lo que `io-threads` no paraleliza esa lógica.

---

## 2. Middleware y overhead por request

- Cada `BaseHTTPMiddleware` (Starlette) envuelve la app en un task group + streams
  por request — coste medible que se apila. No apiles middlewares de instrumentación.
- Instrumentación temporal (timing, perf logging) debe estar **gateada por env
  flag** (default off) tras la fase de diagnóstico — no dejarla loggeando en cada
  request del hot path.

### Patrón Nubank Engineering (ene 2026) — Optimización Táctica + CQRS Event-Driven Read-Model
- **Fase 1 · Táctica (aplicar siempre, sin infraestructura nueva):**
  - **Propagar contexto ya validado** (`tenant`, `user`, `plan`) desde el
    middleware/guard hasta las capas internas en lugar de re-consultarlo en cada
    salto.
  - **Colapsar capas *pass-through*** sin semántica de dominio que solo añaden
    saltos, asignaciones y coste de depuración.
- **Fase 2 · Estructural (solo donde se mida dolor real en P90/P99):**
  - **Caché persistido activo / *read-model* orientado a eventos (CQRS)** con
    **fallback síncrono controlado** hacia la fuente primaria.
  - Reservado en BraidOps para: (1) métricas y contadores de inbox alimentados
    por webhooks, (2) agregados pesados (`MATERIALIZED VIEW` o tabla proyección
    en PG + Valkey/Redis), o (3) integraciones externas lentas.
  - **Evita sobre-ingeniería** en CRUDs normales que un monolito sobre PostgreSQL
    17/18 resuelve sin capas adicionales.

---

## 3. Estados monotónicos

Los estados que solo avanzan (`sent < delivered < read`) NUNCA deben retroceder,
ni en DB ni en UI. Con multi-worker, los webhooks se reordenan: un `delivered`
tardío que llega tras un `read` revierte el estado. Fix: rank por estado +
`GREATEST`/comparación que solo permite avanzar. Aplica a cualquier máquina de
estados con eventos concurrentes.

---

## 4. Agregar de N fuentes externas: el todo-o-nada te congela el dato

Un valor que se compone sumando **varias llamadas a una API externa** (saldos de N
cuentas externas, stock de N almacenes, métricas de N servicios) necesita una regla
explícita para cuando alguna falla. La primera que todo el mundo escribe es:

```ts
// ❌ o contestan todas, o no escribo nada
if (fallidas.length === 0) await guardar(total);
else                       /* dejar el último valor guardado */;
```

El razonamiento es bueno — **nunca mostrar menos dinero del que hay** — y es
correcto para un fallo TRANSITORIO. Para uno **permanente** es un desastre: una
fuente que la cuenta no tiene, o que la credencial no alcanza, falla en CADA tick
del cron, para siempre. El valor queda **congelado** en el último que sí se pudo
escribir, y en pantalla no hay nada que lo diga: se ve un número plausible.

Es un modo de fallar especialmente cruel porque **no se parece a un error**. Se
reporta como "el número no coincide y no se arregla".

### La regla: clasifica POR QUÉ falló, no SI falló

- **«Acá no hay nada que leer»** — la cuenta no tiene ese recurso, la credencial
  no cubre ese permiso. Aporta **cero** y **no impide** consolidar: su cero es un
  dato, no un hueco.
- **«No pude leer»** — bloqueo geográfico, límite de tasa, tiempo agotado, reloj
  corrido. **Sí** impide consolidar: ahí el valor existe y no lo viste.

```ts
const ausentes: Fuente[] = [];   // no existe → cuenta 0
const ilegibles: Fuente[] = [];  // no se pudo leer → bloquea

for (const r of resultados) {
  if (r.ok) { total += r.valor; continue; }
  (esRecursoAusente(r.error) ? ausentes : ilegibles).push(r.fuente);
}
if (ilegibles.length === 0) await guardar(total);   // ← la bisagra
```

Tres cosas que hacen que esto funcione en la práctica:

- **Clasifica por el CÓDIGO del cuerpo, no por el status HTTP.** Las APIs
  devuelven 400 tanto para "no tienes esa cuenta" como para media docena de
  errores que sí son huecos. El código propio del proveedor es lo que distingue.
- **El default es la clase prudente.** Lo que no reconoces se trata como
  ilegible. Una lista de códigos siempre queda corta.
- **Registra las dos clases con severidad distinta** (`log` las ausentes, `error`
  las ilegibles) y nombra en el mensaje las causas externas posibles. Si en cada
  tick aparece la misma fuente como ilegible, es configuración —geografía,
  permisos— y se arregla afuera, no siguiendo sin consolidar para siempre.
- **Expón las ausentes en la respuesta, aparte de los errores.** La pantalla
  necesita poder decir "esta cuenta no tiene ese tipo de subcuenta" sin teñirlo de
  fallo, en vez de dejar al usuario pensando que falta dinero.

### Y expón si el valor mostrado es fresco o el último confirmado
El consumidor no puede distinguirlos solo. Devuelve una bandera (`anchored`,
`fresco`) y **cuelga de ella** el chip de "en vivo" de la interfaz — no de si hay
credenciales configuradas, que solo dice que existe una llave. Un panel que afirma
"en vivo" sobre un dato de hace días es peor que uno que no afirma nada.

---

## 5. Un valor derivado necesita UN escritor, y que se vea cuál es

Cuando una cifra se guarda (no se calcula al leer), audita tres cosas. Suelen
fallar juntas, y cada una esconde a la siguiente:

1. **¿Quién la escribe?** Si la única ruta que la actualiza es un endpoint que
   sólo se llama al abrir cierta pantalla, el valor depende del tráfico. No es una
   fuente de verdad: es un efecto secundario. Ponlo en un trabajo periódico.
2. **¿El botón que el usuario asocia con «actualizar» la toca?** El fallo típico:
   «Sincronizar» dispara la importación de *otra* cosa y no roza el valor que el
   usuario está mirando. Aprieta, no pasa nada, y la conclusión razonable es «está
   roto». Un control que no hace lo que su nombre promete es peor que no tenerlo.
3. **¿Se puede corregir a mano cuando la fuente automática está caída?** Ver §11.

---

## 6. Los candados "esto lo escribe la integración" van por estado, no por etiqueta

Bloquear la edición manual de un campo que mantiene una integración es correcto:
si el cron lo reescribe cada dos minutos, una edición a mano **dura hasta el
próximo ciclo** y promete algo que no se cumple.

Pero si el candado cuelga del TIPO de registro
(`if (registro.origen === 'integracion') throw`), con la integración caída pasa lo
peor: el cron no escribe nada, el dato queda clavado, y **el único registro
equivocado es el único imposible de arreglar**. Eso frena la operación entera por
un problema de credenciales.

```ts
// ❌ por etiqueta: bloquea también cuando nadie más va a escribir
if (registro.origen === 'integracion') throw new Error('lo sincroniza la API');

// ✅ por estado: bloquea sólo mientras la integración de verdad escriba
if (registro.origen === 'integracion' && this.integracion.isConfigured) {
  throw new Error('Lo sincroniza la API cada N minutos; corrígelo en el origen.');
}
```

Lo bueno de la versión por estado es que **se cierra sola**: el día que la
credencial correcta entre al entorno, el flag pasa a true al arrancar, el cron
retoma y el candado vuelve — sobrescribiendo el valor manual con el real, que es
exactamente lo que se quiere. Sin interruptor que alguien tenga que acordarse de
apagar.

**Los dos lados tienen que usar el mismo criterio.** Si la interfaz bloquea el
campo por etiqueta y el backend por estado (o al revés), o el usuario ve un campo
que no puede guardar, o el guardado muere con un mensaje que nadie pidió. Cuelga
los dos del mismo dato — el mismo del que cuelga el indicador de "en vivo".

---

## 7. La caché es opcional, o es un punto único de fallo

Una caché existe para tapar un coste. Cuando se vuelve **obligatoria**, un
servicio auxiliar pasa a ser capaz de tumbar el sistema entero.

La forma correcta:

- **Sin la variable de conexión, el servicio arranca**, avisa una vez, y toda
  operación es un fallo de caché. La plataforma se comporta exactamente igual,
  sólo más lenta.
- **Ninguna operación de caché lanza nunca.** Una caché caída degrada a «leer de
  la base», jamás a un 500.
- **Y eso se prueba.** Una prueba que arranca el servicio sin la variable y
  comprueba que responde es lo que impide que alguien lo convierta en obligatorio
  sin darse cuenta.

**La excepción que confirma la regla:** un contador de límite de tasa **no es una
caché**. Ahí el almacén compartido no está tapando un coste, está sosteniendo un
techo — y si desaparece con una variable de entorno, el techo desaparece con él.
Ese caso se cuenta en los dos sitios (compartido **y** en memoria del proceso) y
se corta si cualquiera de los dos se pasa. Ver `gaspar`,
`superficie-expuesta.md`.

---

## 8. No caches el dinero

Movimientos, saldos, totales y cualquier cifra que alguien pueda corregir van
**siempre frescos**.

El razonamiento no es de rendimiento, es de confianza: **una plataforma
financiera que muestra una cifra vieja después de que alguien la corrigió es peor
que una lenta**. El usuario no tiene forma de saber cuál de las dos cifras es la
buena, y a partir de ahí desconfía de todas.

Esos números se arreglan **quitando viajes** (`capa-datos.md` §2 y §6), no
añadiendo caducidad.

Y si un valor mostrado puede no ser fresco por otra razón —una integración que no
respondió—, **la respuesta lleva una bandera que lo dice** y la interfaz cuelga de
ella su indicador de «en vivo». Nunca cuelgues ese indicador de «hay credenciales
configuradas»: eso sólo prueba que existe una llave, no que el dato de hoy se
pudo leer.

---

## 9. Trabajo diferido: lo que no tiene que pasar dentro de la petición

| Va a una cola | Por qué |
|---|---|
| Informes y exportaciones | Segundos o minutos; la petición no debe esperarlos |
| Envío de correo y notificaciones | Un tercero lento no puede colgar al usuario |
| Procesamiento de archivos e imágenes | CPU que bloquea a los demás |
| Reindexado, recálculos masivos | Trabajo por lotes, no interactivo |
| Llamadas a modelos y APIs pesadas | Latencia impredecible |

Tres reglas:

- **La petición devuelve un identificador de trabajo**, y hay forma de consultar
  su estado. Un trabajo que se lanza y nadie puede seguir es un agujero negro.
- **El trabajo es idempotente**: puede reintentarse.
- **Y los trabajos programados se registran**: cuándo corrieron, cuánto tardaron,
  qué hicieron. Un cron silencioso que lleva semanas fallando es indistinguible
  de uno que funciona.

**Y responde rápido a los webhooks**: verificar y encolar. Un webhook lento
provoca reintentos del proveedor que multiplican la carga justo cuando ya vas
apretado.

---

## 10. Escalar horizontalmente: lo que se rompe primero

Antes de levantar la segunda réplica, busca el estado que vive en memoria:

- **El booleano de «ya estoy sincronizando» de un cron.** Con dos réplicas, dos
  crones. Cámbialo por un lock de base (advisory lock) o fija una sola réplica —
  pero decídelo **antes**, no cuando aparezcan los duplicados.
- **Los contadores en memoria** (límites, topes de concurrencia) dejan de ser un
  techo común.
- **Las conexiones vivas** (sockets, sesiones de tiempo real) son locales al
  proceso por naturaleza: no intentes serializarlas, guarda sólo su metadata.
- **El presupuesto de conexiones a la base** se recalcula: más procesos × su pool
  puede pasarse del límite del pooler, y el fallo en pico es abrupto.

---

## 11. Redis no es «una caché»: es una caja de estructuras O(1)

Casi todo el valor de Redis se pierde usándolo sólo como `GET`/`SET` de JSON. Lo
que lo hace insustituible es que ofrece **estructuras con complejidad garantizada,
compartidas entre procesos y atómicas**.

| Estructura | Coste | Para qué sirve de verdad |
|---|---|---|
| String + `INCR` | O(1) | Contadores, límites de tasa, topes de concurrencia |
| `SET k v NX EX` | O(1) | Cerrojo distribuido, idempotencia, «sólo una vez» |
| Hash | O(1) por campo | Objeto con campos que se actualizan sueltos |
| Set | O(1) añadir/pertenencia | Conjuntos de permisos, «ya visto», deduplicación |
| **Sorted Set** | O(log n) | Rankings, colas por prioridad, **ventana deslizante**, planificación por tiempo |
| List | O(1) en los extremos | Cola simple (`LPUSH`/`BRPOP`) |
| Stream | O(1) añadir | Cola con grupos de consumo y confirmación |
| HyperLogLog | O(1), 12 KB fijos | «Cuántos únicos» con ~0,8 % de error y memoria constante |
| Bitmap | O(1) por bit | Presencia/actividad diaria por usuario, muy compacto |

Cuatro técnicas que multiplican el rendimiento:

- **Pipelining.** N comandos en un viaje. Cien `GET` sueltos son cien RTT; un
  pipeline es uno. Es la diferencia entre 100 ms y 1 ms.
- **`MGET`/`MSET`** para lo mismo cuando aplica.
- **Scripts Lua**: varias operaciones **atómicas** sin ida y vuelta. Es la manera
  correcta de hacer «lee, decide y escribe» sin carrera (un límite de tasa por
  ventana deslizante, un tope de concurrencia con reserva).
- **Nunca `KEYS` en producción** — es O(n) sobre todo el espacio de claves y
  bloquea el servidor. Usa `SCAN`, o mejor, no necesites recorrer.

Y dos advertencias: **Redis es de un solo hilo** (un comando lento bloquea a
todos) y **no es tu base de datos** (durabilidad limitada). Es la capa caliente y
efímera, no el registro.

---

## 12. Colas: contrapresión, orden y lo que pasa cuando fallan

Encolar no es magia: mueve el problema de sitio. Lo que decide si mejora algo son
cuatro propiedades que hay que elegir a conciencia:

- **Contrapresión.** ¿Qué pasa cuando entra más trabajo del que sale? Sin límite,
  la cola crece hasta que la memoria o el disco se acaban, y el sistema muere de
  forma poco elegante. Pon un techo y decide: rechazar (429), descartar lo viejo,
  o degradar. **Una cola sin techo es un fallo diferido.**
- **Orden.** La mayoría de las colas **no** garantizan orden global. Si dos
  eventos del mismo recurso deben procesarse en secuencia, necesitas una clave de
  partición que los mande al mismo consumidor — o un diseño que tolere el
  desorden (§3, estados monotónicos).
- **Reintentos y cola de fallidos.** Reintento con backoff **y jitter**, un techo
  de intentos, y una cola de mensajes muertos con lo necesario para reprocesar.
  Sin cola de fallidos, un mensaje envenenado se reintenta para siempre y consume
  la capacidad de los sanos.
- **Ventana de visibilidad.** Si el consumidor tarda más que la ventana, el
  mensaje se reparte dos veces. Por eso **todo consumidor es idempotente**, sin
  excepción.

**Y mide la profundidad de la cola, no sólo el throughput.** Una cola que crece
despacio es un sistema que ya no da abasto; se ve semanas antes del incidente.

---

## 13. Agrupar, coalescer y no repetir trabajo

Tres técnicas que convierten N operaciones en una:

- **Batching**: acumula durante unos milisegundos y manda un lote. Un `INSERT` de
  500 filas cuesta muchísimo menos que 500 `INSERT`. Aplica igual a llamadas a
  terceros con API de lote.
- **Coalescing de peticiones en vuelo** (*single-flight*): si llegan 50 peticiones
  del mismo dato mientras la primera está en curso, **todas esperan a la primera**
  en vez de disparar 50. Es lo que evita la estampida cuando caduca una entrada
  de caché popular.
  ```ts
  const enVuelo = new Map<string, Promise<T>>();
  function unaSola(clave: string, fn: () => Promise<T>) {
    const ya = enVuelo.get(clave);
    if (ya) return ya;
    const p = fn().finally(() => enVuelo.delete(clave));
    enVuelo.set(clave, p);
    return p;
  }
  ```
- **Caducidades con jitter.** Si mil entradas se cachearon a la vez con el mismo
  TTL, caducan a la vez y la estampida es sincronizada. Añade un porcentaje
  aleatorio al TTL. Lo mismo para los reintentos: sin jitter, los clientes
  reintentan todos en el mismo instante.

---

## 14. Presupuesto de latencia y aislamiento de fallos

- **Los timeouts se presupuestan de arriba abajo.** Si el usuario espera como
  máximo 3 s y hay tres saltos, cada uno no puede tener 30 s de timeout «por si
  acaso»: el primero se come el presupuesto entero. Cada llamada recibe **el
  tiempo que queda**, y se propaga.
- **Timeout sin cancelación no sirve de nada.** Si abandonas la espera pero el
  trabajo sigue corriendo, has perdido la respuesta y conservado el coste.
  Propaga la cancelación (`AbortSignal`, contexto, `statement_timeout`).
- **Bulkhead**: pools separados por clase de trabajo. Si las llamadas a un tercero
  lento comparten pool con las consultas del camino principal, el tercero tumba
  todo. Sepáralos y el daño queda contenido.
- **Cortacircuitos con reapertura gradual.** Tras cortar, no vuelvas a abrir de
  golpe: deja pasar unas pocas peticiones de prueba. Abrir de golpe contra un
  servicio que se está recuperando lo vuelve a tumbar.
- **Degrada con intención.** Define de antemano qué se apaga primero cuando hay
  presión: recomendaciones antes que el carrito, analítica antes que el pago.

---

## 15. Transporte: lo que cuesta antes de llegar a tu código

- **Compresión** (`gzip`/`brotli`) en el proxy. Una línea de configuración que
  suele ganar más que una semana de ajustes.
- **Keep-alive y reutilización de conexiones** hacia terceros: sin él, cada
  llamada paga TCP + TLS. Usa un cliente con pool, no uno nuevo por petición.
- **Serialización.** En respuestas grandes, generar el JSON puede costar más que
  la consulta. Streaming en vez de construir todo en memoria; y no serialices
  campos que nadie usa.
- **Caché HTTP en el borde.** Lo que es igual para todos (catálogos, activos,
  páginas públicas) se sirve desde una CDN: es la única O(1) que además no toca tu
  infraestructura. `Cache-Control` explícito, `ETag` para revalidar barato, y
  `stale-while-revalidate` para servir al instante mientras se refresca.
- **HTTP/2 o superior** elimina el bloqueo por cabeza de línea: deja de hacer
  trucos de sharding de dominios pensados para HTTP/1.

---

## 16. Arranque en frío, autoescalado y el coste de arrancar

- **Un proceso que tarda en estar listo no debe recibir tráfico**: sonda de
  preparación separada de la de vida. Sin eso, cada despliegue tira peticiones.
- **Precalienta lo caro**: pool de conexiones, compilación JIT, caché local
  mínima. Un primer usuario que paga el arranque del sistema es un usuario que
  cree que la aplicación es lenta.
- **El autoescalado reacciona tarde por definición.** Escala por una señal
  adelantada (profundidad de cola, concurrencia) mejor que por CPU, y ten un
  suelo que aguante el pico normal sin escalar.
- **Cada réplica nueva abre conexiones.** Recalcula el presupuesto del pool antes
  de subir el máximo de réplicas, o el autoescalado tumba la base justo en el pico
  (`capa-datos.md` §5).

### Notas de rendimiento por runtime (2025–2026)
- **Java 24/25 LTS:** **JEP 491** elimina el *pinning* de Virtual Threads en
  bloques `synchronized` (desbloquea librerías JDBC/legacy); **JEP 506** (*Scoped
  Values*) sustituye `ThreadLocal` de forma inmutable y **JEP 519** (*Compact Object
  Headers*) reduce la huella de heap sin cambiar código.
- **Go 1.25/1.26:** `GOMAXPROCS` *cgroup-aware* en contenedores (1.25), **Green Tea
  GC** por defecto con −10–40 % de overhead de GC y llamadas **cgo ~−30 %** (1.26).
- **No adoptar por defecto — Python 3.14 *free-threaded* (no-GIL):** en backends web
  I/O-bound mantiene penalización single-thread de ~5–10 % y extensiones C no
  thread-safe reactivan el GIL. Sigue usando `asyncio` + pools multi-worker/colas.

### Rendimiento y observabilidad de agentes IA (checklist compacto)
- [ ] **Prefijo estático cacheable** (*prompt/context caching*): sistema, esquema y
      tools fijos al inicio; nada dinámico (fechas/IDs) que invalide la caché.
- [ ] **Topes duros** de iteraciones/pasos, timeout total y presupuesto por flujo.
- [ ] ***Spend caps*** y alertas por tenant/agente antes de exponer llamadas en bucle.
- [ ] **Trazas OTel GenAI** (`open-telemetry/semantic-conventions-genai`, spans
      `invoke_agent`/`chat`/`execute_tool`, tokens `reasoning` y `cache_read`) tras
      **wrapper propio** (estado *Development*) y censurando PII en origen.

---

## 17. Antes de dar por buena una optimización de esta capa

- [ ] Ningún dato editable está cacheado.
- [ ] Cada entrada de caché tiene invalidación en **todas** las rutas que mutan su
      fuente, y va después del commit.
- [ ] El sistema arranca y funciona sin la caché.
- [ ] Ningún trabajo pesado ocurre dentro de la petición.
- [ ] Todo I/O externo tiene timeout, reintento con backoff y degradación.
- [ ] Ningún valor agregado de N fuentes se congela ante un fallo permanente de
      una sola.
- [ ] Todo valor derivado que se guarda tiene **un** escritor identificable, y un
      camino manual cuando ese escritor está caído.
- [ ] La instrumentación temporal está detrás de una bandera, apagada.
- [ ] Ninguna cola puede crecer sin techo.
- [ ] Todo consumidor de cola es idempotente y hay cola de fallidos.
- [ ] Los timeouts se presupuestan de arriba abajo y propagan cancelación.
- [ ] Los reintentos y las caducidades llevan jitter.
- [ ] Las peticiones simultáneas del mismo dato se coalescen.
- [ ] Los terceros lentos no comparten pool con el camino principal.
- [ ] La respuesta va comprimida y no serializa campos que nadie usa.
