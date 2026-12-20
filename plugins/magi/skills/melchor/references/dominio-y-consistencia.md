# Referencia — Modelado del dominio, transacciones y consistencia

El modelo de datos es la decisión más cara de revertir de todo el sistema. Se toma
al principio, cuando menos se sabe, y después la sostienen años de código.

Esta referencia trata de tomarla con criterio, y de las cuatro cosas que casi
todos los sistemas modelan mal: **el tiempo, el dinero, los identificadores y los
estados**.

---

## 1. Modela el negocio, no las pantallas

El error de origen es diseñar las tablas a partir de la primera interfaz. Las
pantallas cambian cada trimestre; el negocio, no.

- **Usa las palabras del negocio.** Si en la empresa dicen «expediente», la tabla
  se llama `expedientes`. Un glosario compartido entre código y conversación
  elimina una clase entera de malentendidos.
- **Un concepto, un sitio.** Si «cliente» significa dos cosas distintas en dos
  módulos, son dos conceptos y necesitan dos nombres. Forzarlos a una tabla común
  es cómo aparecen las columnas que sólo aplican a la mitad de las filas.
- **Modela los hechos, no sólo los estados.** «El pedido está pagado» es un estado;
  «el 4 de marzo entró un pago de 120 € con referencia X» es un hecho. Los hechos
  permiten reconstruir estados; los estados no permiten reconstruir hechos. En
  dominios con dinero o auditoría, **guarda los hechos**.
- **Distingue lo que se mide de lo que describe.** Los hechos crecen sin parar
  (movimientos, eventos, mediciones); las descripciones son pocas y se editan
  (clientes, productos). Se indexan, se archivan y se auditan distinto.

---

## 2. Agregados: qué se guarda junto y qué se guarda a la vez

Un **agregado** es el conjunto de datos que debe cambiar de forma atómica porque
comparten una regla. Es la unidad de transacción, y elegir sus fronteras es el 80 %
del diseño.

> Un pedido y sus líneas son un agregado: «el total es la suma de las líneas» sólo
> se puede garantizar si cambian juntos. El pedido y el **cliente** no lo son:
> nada obliga a cambiarlos a la vez.

Tres reglas prácticas:

1. **Una transacción, un agregado.** Si una operación necesita modificar
   atómicamente dos cosas grandes, o son el mismo agregado, o la consistencia entre
   ellas puede ser eventual (§5).
2. **Fuera del agregado, se referencia por identificador**, no se arrastra el
   objeto entero. Es lo que impide que el sistema se convierta en un grafo donde
   cualquier cambio toca todo.
3. **Los invariantes viven dentro.** «No se puede cancelar un pedido ya enviado»
   se comprueba en un solo sitio, y donde sea posible, se ancla en la base
   (`datos-y-esquema.md` §1).

**El agregado demasiado grande** se detecta por contención: todo el mundo bloquea
la misma fila. **El demasiado pequeño**, por invariantes que nadie puede
garantizar.

---

## 3. La transacción: qué entra y qué no

```python
# ❌ la transacción abierta mientras se espera a un tercero:
#    bloqueos retenidos durante toda la latencia de otro
with db.begin():
    pedido = crear_pedido(...)
    cobro  = pasarela.cobrar(...)        # ← 400 ms, o 30 s, o nunca
    marcar_pagado(pedido, cobro.id)

# ✅ la transacción sólo abarca lo tuyo; lo externo va fuera y se reconcilia
with db.begin():
    pedido = crear_pedido(estado="pendiente_pago")
cobro = pasarela.cobrar(..., idempotency_key=pedido.id)
with db.begin():
    marcar_pagado(pedido.id, cobro.id)   # idempotente: puede repetirse
```

- **Nunca I/O externo dentro de una transacción.**
- **Transacciones cortas y con un orden de bloqueo estable** (`baltasar`,
  `capa-datos.md` §9).
- **El estado intermedio es parte del modelo.** `pendiente_pago` no es un detalle
  feo: es la verdad de que hay una operación en vuelo. Esconderlo es lo que produce
  pedidos fantasma cuando algo falla en medio.
- **Y necesita un barrido de reconciliación**: qué pasa con lo que lleva veinte
  minutos «pendiente». Sin él, el estado intermedio es una fuga lenta.

---

## 4. Máquinas de estado explícitas

Cuando algo tiene estados, **la lista de transiciones válidas se escribe una vez**:

```ts
const TRANSICIONES = {
  borrador:  ["emitido", "anulado"],
  emitido:   ["pagado", "anulado"],
  pagado:    [],                       // terminal
  anulado:   [],
} as const;

function transicionar(actual: Estado, siguiente: Estado) {
  if (!TRANSICIONES[actual].includes(siguiente))
    throw new ErrorDeDominio(`no se puede pasar de ${actual} a ${siguiente}`);
}
```

- **Un `PATCH` que acepta cualquier estado no es una máquina de estados**: es un
  campo de texto con nombre bonito.
- **Los estados terminales son terminales.** Un pedido pagado que vuelve a
  borrador es un descuadre.
- **Con eventos concurrentes, los estados que sólo avanzan tienen que resistir el
  desorden**: da un rango a cada estado y aplica sólo si es mayor. Un evento
  «entregado» que llega tarde no puede revertir un «recibido» (`baltasar`,
  `capa-backend.md` §3).
- **Registra la transición, no sólo el estado final** si importa el cuándo y el
  quién.

---

## 5. Consistencia eventual — y cómo no mentir con ella

En cuanto hay dos sistemas (base y buscador, base y caché, base y tercero), la
consistencia perfecta desaparece. La pregunta no es si aceptarla, sino **dónde**.

- **Lo que el usuario acaba de hacer, lo tiene que ver.** «Lee lo que escribiste»
  es innegociable: después de escribir, lee de la fuente primaria durante esa
  sesión.
- **Lo demás puede ir con retraso** si el retraso está **acotado y es visible**.
  «Actualizado hace 2 min» es honesto; una cifra vieja sin etiqueta, no.
- **Escoge deliberadamente qué se sacrifica.** Un contador de «me gusta» puede ir
  con retraso; un saldo, no.

### El problema de la doble escritura, y el patrón que lo resuelve

```python
# ❌ dos sistemas, sin transacción común: si el segundo falla, quedan desalineados
db.commit()
cola.publicar(evento)     # ← si esto falla, el evento se perdió para siempre
```

**Bandeja de salida (outbox):** el evento se escribe **en la misma transacción**
que el cambio, en una tabla; un proceso aparte lo publica y lo marca enviado.

```sql
begin;
  update pedidos set estado = 'pagado' where id = $1;
  insert into bandeja_salida (tipo, payload) values ('pedido.pagado', $2);
commit;   -- o pasan las dos, o no pasa ninguna
```

Con eso el evento se publica **al menos una vez** — nunca cero. Y como puede
publicarse dos veces, **todo consumidor es idempotente**. Esa pareja
(*al menos una vez* + *consumidor idempotente*) es la que hace que los sistemas
distribuidos funcionen en la práctica.

### Procesos largos con varios pasos
Cuando una operación cruza varios servicios y no hay transacción común, la
alternativa es una secuencia de pasos **con compensación**: si el paso 3 falla, se
deshacen el 2 y el 1 con acciones explícitas (reembolsar, liberar, cancelar).

- **Cada paso es idempotente y tiene su compensación escrita.**
- **El estado del proceso se persiste**, o no se puede reanudar tras un reinicio.
- **Y esto es caro.** Antes de montarlo, pregunta si de verdad hacen falta varios
  servicios: dentro de una base, una transacción resuelve lo mismo gratis.

#### Árbol de decisión: Durable Execution
1. **`Outbox` + BullMQ / Celery (por defecto):** jobs aislados (correo, PDF, webhooks) y consistencia DB→evento.
2. **DBOS Transact (sobre tu propio Postgres) o Cloudflare Workflows (si ya corres en Workers):** escalón intermedio para flujos multi-paso o agentes IA con *human-in-the-loop* y esperas largas sin operar un clúster adicional.
3. **Temporal / Restate:** solo para sagas críticas multi-equipo de larga duración o alta concurrencia stateful con equipo dedicado — **no por defecto** en monolitos modulares o SaaS PYME.

> **No adoptar por defecto — Local-First / Sync Engines (ElectricSQL, Zero, PowerSync):** en B2B/CRM multi-tenant chocan con el backend único, dificultan la regla «CRUD no se cachea» y elevan el riesgo cross-tenant al espejar autorización en *Shapes* o *sync rules*. Reconsiderar solo ante requisito real de operación offline de campo o colaboración multiplayer.

---

## 6. El tiempo: el que más errores silenciosos produce

- **Guarda instantes en UTC con zona** (`timestamptz`). Guardar «hora local» sin
  zona es perder información que no se recupera.
- **La zona es del usuario, no del servidor.** Un informe «de ayer» depende de
  dónde está quien pregunta. Decide y **escribe** cuál manda: la del usuario, la de
  la empresa, o UTC.
- **Fecha civil ≠ instante.** Un cumpleaños, un vencimiento o un día festivo son
  fechas sin hora: guardarlas como instante los mueve un día según la zona. Ése es
  el bug clásico de «se ve el día anterior».
- **Los días no duran 24 horas** (cambios de horario) y algunos no existen. «Sumar
  un día» no es «sumar 86 400 segundos»: usa una biblioteca con reglas de
  calendario.
- **Los intervalos son semiabiertos**: `[inicio, fin)`. Con `<=` en los dos
  extremos, el registro de las 23:59:59.999 se cuenta dos veces o ninguna.
- **El reloj del cliente miente.** Todo lo que importa (caducidades, marcas de
  auditoría, orden) se sella en el servidor.
- **Y no ordenes por marca de tiempo sin desempate**: dos filas del mismo
  milisegundo hacen que el orden sea aleatorio, y con paginación por cursor eso
  pierde filas.

---

## 7. El dinero

- **Decimal exacto**, en la base (`numeric`) y en el código (decimal, o enteros de
  la unidad mínima). **`float` nunca**: `0.1 + 0.2` no es `0.3`, y un saldo mal
  redondeado es un descuadre real, no un detalle de presentación.
- **La moneda viaja con el importe.** Un número sin moneda es una bomba en cuanto
  aparece el segundo país.
- **La regla de redondeo se decide y se escribe** (cuántos decimales, en qué
  dirección, en qué momento). Redondear en pasos distintos da resultados
  distintos: redondea al final, o define exactamente dónde.
- **La conversión de moneda es un hecho con fecha**: guarda el importe original, la
  tasa usada y cuándo. Recalcular con la tasa de hoy reescribe el pasado.
- **Reparte sin perder céntimos.** Dividir 100 entre 3 y guardar tres veces 33,33
  pierde un céntimo: asigna el resto explícitamente a alguien.
- **Los totales que se guardan se reconcilian.** Si `total` es una columna, tiene
  que haber algo que compruebe que sigue siendo la suma.

---

## 8. Identificadores

| Tipo | A favor | En contra |
|---|---|---|
| **Entero secuencial** | Compacto, ordenado, índices felices | **Enumerable**: expone volumen y permite recorrer el catálogo |
| **UUID v4** | No adivinable, generable en el cliente | Aleatorio: fragmenta el índice al insertar, 16 bytes |
| **UUID v7 / ULID** | No adivinable **y ordenado en el tiempo** | Revela el instante de creación |
| **Clave natural** (email, NIF) | Sin duplicados por definición | **Cambia** — y entonces cambia en veinte tablas |

Lo que resuelve casi todos los casos: **clave primaria interna ordenada
(secuencial o UUIDv7) + identificador público no adivinable** cuando el recurso se
expone. Dos columnas, cero dilemas.

Y dos reglas:
- **Las claves naturales no son claves primarias.** Un email cambia; un documento
  se corrige. Ponles `UNIQUE` y una clave sustituta como primaria.
- **Un identificador nunca se reutiliza**, aunque la fila se borre.

---

## 9. Cambios de esquema sin parar el mundo: expandir y contraer

Renombrar una columna en producción rompe a todo el que la usa. El patrón seguro
tiene tres despliegues:

1. **Expandir** — añade lo nuevo, deja lo viejo. Escribe en **los dos** sitios;
   lee del viejo.
2. **Migrar** — rellena lo nuevo por lotes; cambia las lecturas a lo nuevo;
   verifica que coinciden.
3. **Contraer** — deja de escribir lo viejo, y en un despliegue posterior, bórralo.

Reglas que evitan incidentes:
- **La migración es idempotente y por lotes**, con marcador de avance: una que
  bloquea la tabla media hora es una caída.
- **Añadir una columna `NOT NULL` sin defecto reescribe la tabla.** Añádela
  nullable, rellena, y después pon la restricción (`NOT VALID` + `VALIDATE` para no
  bloquear).
- **Los índices, `CONCURRENTLY`.**
- **La versión anterior del código tiene que seguir funcionando** durante el
  despliegue: hay minutos con las dos vivas.

---

## 10. Multi-tenancy: la decisión que no se revierte

Ver el catálogo en `decisiones-y-tradeoffs.md` §4. Lo que aquí importa es el
invariante:

> **El identificador de tenant sale SIEMPRE de la identidad autenticada, nunca de
> la petición.** Y el filtro se pliega en la consulta de datos, no en un `if`
> aparte.

Y lo que hace que se sostenga con el tiempo: **un solo camino de acceso**
(`repositorio.paraTenant(id)`) y una regla de lint que prohíba el acceso directo.
Sin eso, el aislamiento depende de que nadie se olvide nunca — y alguien se olvida.

---

## 11. Checklist

- [ ] Los nombres del modelo son los del negocio, y significan una sola cosa.
- [ ] Las fronteras de agregado están claras: qué cambia junto y qué no.
- [ ] Ninguna transacción hace I/O externo.
- [ ] Los estados intermedios existen en el modelo y hay quien los reconcilia.
- [ ] Las transiciones de estado están declaradas en un solo sitio.
- [ ] Lo que cruza dos sistemas usa bandeja de salida, y los consumidores son
      idempotentes.
- [ ] Los instantes llevan zona; las fechas civiles no son instantes.
- [ ] El dinero es decimal exacto y viaja con su moneda.
- [ ] Los identificadores públicos no son enumerables.
- [ ] Los cambios de esquema siguen expandir → migrar → contraer.
