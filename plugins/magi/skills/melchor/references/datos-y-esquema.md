# Referencia — Praxis de datos y esquema

El esquema es el contrato más duro que tienes: es el único que ningún código
puede saltarse.

---

## 1. Lo que es un constraint no se comprueba en el código

Un `if` en el servicio es una intención; un constraint es una garantía. Todo lo
que deba ser cierto **siempre** va en la base:

| Regla | Cómo se expresa |
|---|---|
| Este campo no puede faltar | `NOT NULL` |
| Este valor sólo puede ser uno de estos | `CHECK (x in (...))` o un tipo enumerado |
| No puede haber dos de esto | `UNIQUE`, o un índice **parcial** con su condición |
| Esto apunta a algo que existe | Clave foránea |
| Este par tiene que ser coherente | `CHECK` sobre las dos columnas |

**El índice parcial es el que más se olvida y el que más resuelve.** «No puede
haber dos períodos del mismo tipo en el mismo mes, pero sí varios
excepcionales» es una línea:

```sql
create unique index if not exists periodos_mes_tipo_uq
  on periodos (mes, tipo) where tipo <> 'excepcional';
```

Sin ella, la aplicación tiene que «elegir uno» en silencio cuando hay dos — que es
exactamente el tipo de decisión que un sistema no debería tomar solo.

---

## 2. Lo que se declara no se deduce

**Si un dato es una decisión del negocio, es una columna. No lo infieras.**

El patrón, con un ejemplo común — **los tramos de un ciclo** (piensa en períodos,
turnos o fases): una tabla los guarda y ninguna columna dice de qué tipo es cada
uno, así que cada capa lo deduce a su manera. Una numera por posición (un tramo
extra corre el número de todos los demás). Otra deduce por la fecha (se rompe en
cuanto un tramo se cierra a caballo entre dos ciclos). Y suele haber una tercera
columna, pensada justo para esto, que el código escribe siempre nula.

Las dos deducciones fallan por lo mismo: **el dominio admite un caso que ninguna
contempla** — aquí, un tramo que cubre el ciclo entero. Ambas le inventan una
mitad que no existe.

La solución no es elegir la mejor deducción, es **declararlo**:

```sql
tipo text not null check (tipo in ('inicial','intermedio','completo','excepcional'))
```

y si hay una columna numérica heredada, dejarla como **espejo atado por un
`CHECK`** que sólo un helper puede escribir — escribirla a mano falla.

Con eso la pantalla puede **decir lo que hay** en vez de dibujar dos casillas en
cero para un tramo que se cerró de una sola vez.

> Un dato inferido es una regla escondida en el código de presentación. La
> segunda pantalla que lo infiera lo hará distinto.

---

## 3. Un documento emitido es una foto, no una consulta

Facturas, recibos, contratos, comprobantes: **lo que se imprimió se copia, no se
referencia**.

```sql
-- ✅ el documento guarda su propia verdad
create table documento_items (
  documento_id  uuid references documentos(id),
  producto_id   uuid references productos(id),   -- para trazar
  descripcion   text not null,                   -- copia
  precio        numeric(14,2) not null,          -- copia
  metodo_pago   text                             -- copia
);
```

Si el precio se lee del catálogo al imprimir, **cambiar el catálogo reescribe el
pasado**. Guarda la clave foránea para poder trazar, y la copia para poder
reimprimir.

Lo mismo con los datos del emisor (membrete, dirección, identificación fiscal) y
los del cliente: se copian al documento en el momento de emitirlo.

---

## 4. Numeración y correlativos

Un número de documento es un recurso compartido y un punto de carrera clásico.

- **Se reserva en la base, en una transacción**, no en el backend con dos viajes.
- **`UPDATE ... RETURNING` sobre la fila del contador** serializa a los
  concurrentes.
- Si el formato tiene bandas o tandas (`001-1000` que al llegar a `1999` pasa a
  `002-1000`), **el salto es parte de la misma transacción** que la reserva.

### Y cuidado al leer el número de vuelta
Si necesitas la parte numérica de un número compuesto, **corta por el último
separador**:

```sql
-- ✅ 001-1004 → 1004
v_resto := regexp_replace(v_numero, '^.*-', '');
v_resto := regexp_replace(v_resto, '\D', '', 'g');
```

Quitar el prefijo y juntar todos los dígitos lee `001-1004` como `11004`, y a
partir de ahí el orden y los máximos mienten.

---

## 5. Borrado suave

`deleted_at timestamptz`, y todas las lecturas filtran. Tres detalles:

- **Las filas siguen ahí.** Si el motor publica la tabla por HTTP y la política no
  filtra `deleted_at`, se leen igual.
- **Las tablas hijas siguen la visibilidad del padre.** Las líneas de un documento
  borrado que se leen «porque nadie las filtró» anulan la mitad del borrado.
- **Una sola puerta de baja.** Si hay dos endpoints que dan de baja la misma
  entidad con reglas distintas, las reglas divergen y se usa la débil. Consolida.

---

## 6. Auditoría

- Trigger de auditoría en toda tabla sensible: quién, qué, cuándo, antes y
  después.
- **Engánchalo en la misma migración que crea la tabla.** Lo que no se enganchó
  ahí no se engancha nunca.
- **Registra el actor real.** Si todo entra por el rol de servicio, el actor queda
  nulo salvo que el backend lo pase.
- **En PostgreSQL 18, usa `OLD` y `NEW` en `RETURNING`** (`INSERT`/`UPDATE`/`DELETE`/`MERGE`)
  para capturar estado previo y nuevo o validar transiciones en **1 RTT** sin `SELECT` previo ni CTE.
- **Los diffs se calculan al leer**, no se guardan: guardarlos duplica el dato y
  se desincroniza.

---

## 7. Vistas y columnas derivadas

- **Una vista es una definición compartida.** Si dos pantallas necesitan «lo
  mismo», que ambas lean la vista — es lo que impide que una diga una cosa y la
  otra, otra.
- **Cruza por una llave estable, no por un nombre.** Una vista que une dos
  directorios de personas por `lower(nombre)` desvincula a alguien de su historial
  en cuanto se corrige una tilde, y duplica a los homónimos. **El nombre es un
  dato editable.** Añade una llave y prefiérela.
- **Las columnas generadas y los espejos que mantiene un trigger no se escriben.**
  En PostgreSQL 18, `GENERATED ALWAYS AS (...) VIRTUAL` es el default (calcula al leer,
  sin disco ni coste en escritura; indica `STORED` solo si necesitas indexar o persistir).
  El API tiene que **rechazar con un motivo** si llegan en un `PATCH`; ignorarlas
  en silencio hace creer a quien las mandó que se guardaron.

---

## 8. Migraciones

- **Idempotentes**: `if not exists`, `on conflict do nothing`, bloques que ignoran
  el duplicado. Correrlas dos veces no rompe ni duplica.
- **Sin estado de sesión** si el runner manda los statements por separado: un
  `begin;` suelto da apariencia de atomicidad sin la atomicidad, y una tabla
  temporal no sobrevive al siguiente statement.
- **Verificación al final, y que aborte** si el estado no es el buscado. Un
  `REVOKE` sobre un objeto de otro dueño emite un aviso, no un error: la migración
  «corre bien» sin hacer nada.
- **No verifiques con un umbral que el tiempo rompe.** «Ninguna fila de esta
  clase» puede ser cierto hoy por casualidad. Informa con avisos lo informativo;
  aborta sólo con invariantes que deban ser ciertos siempre.
- **Los cambios que rompen datos existentes** (re-cifrar, `NOT NULL` con backfill,
  cambiar un formato) son ventanas coordinadas con plan de reversión.
- **Comprueba cuál es la cabeza REAL de la base** antes de encadenar. Si el
  contenedor no aplica migraciones al arrancar, el árbol local y la base divergen
  y una migración se aplica sobre un estado que no esperaba.

---

## 9. Agregación: la función que define lo que las cifras significan

Una pantalla de resumen es **una** llamada a una función que devuelve un árbol,
no N listados que el cliente reduce (ver la skill `baltasar` para el
coste medido).

Pero lo importante no es el rendimiento: es que **la función es el sitio donde las
reglas quedan escritas una vez**. Qué se cuenta, qué se excluye, a qué tasa se
convierte, qué tabla no participa. Si cada pantalla lo decide por su cuenta, dos
pantallas dan cifras distintas del mismo mes y ninguna es obviamente la
equivocada.

Los cuatro arquetipos de regla que sólo deben existir una vez — reconócelos en tu
dominio, porque los vas a tener:

- **La conversión.** Cuando un importe llega en otra unidad (otra moneda, otra
  escala), a qué tasa y en qué momento se convierte es una decisión, no una
  cuenta. Dos pantallas que eligen distinto dan cifras distintas y **las dos
  parecen correctas**.
- **La exclusión.** Lo que vive en otra tabla o pertenece a otra categoría no se
  suma dos veces. Esa exclusión tiene que estar **escrita y ser deliberada**, no
  ser un olvido afortunado que el próximo `JOIN` deshace.
- **La reclasificación.** Un movimiento que no cuenta para el total puede seguir
  siendo relevante: sale en el desglose, para que la pantalla pueda
  **declararlo** en vez de esconderlo. Ocultar y no contar no son lo mismo.
- **El criterio de rango.** «¿Un período a caballo entre dos meses entra entero,
  se parte, o no entra?» se decide **una vez** y lo usan todas las pantallas que
  informan sobre él. Duplicarlo es exactamente cómo dos módulos informan cifras
  distintas del mismo mes y nadie sabe cuál creer.

> Si no puedes señalar el único sitio donde vive cada una de esas cuatro, tu
> sistema ya tiene dos respuestas para la misma pregunta.

---

## 10. Índices

- **Índice por cada patrón de filtro real**, no por cada columna. Y compuestos en
  el orden en que se filtra.
- **Índice parcial** cuando la consulta siempre lleva la misma condición
  (`where deleted_at is null`): más pequeño y más rápido.
- **Mide antes y después.** Un índice que no cambia el plan es coste de escritura
  sin beneficio.
- **Mira los índices que nadie usa** (`pg_stat_user_indexes`): cada uno se paga en
  cada `INSERT`.

---

## 11. Normalizar, y cuándo dejar de hacerlo

**Normaliza por defecto.** Un dato en un solo sitio no puede contradecirse consigo
mismo, y ésa es la propiedad que hace que un sistema siga siendo creíble a los tres
años.

**Denormaliza sólo con una razón medida**, y de estas tres:

| Razón | Qué se copia | Qué hay que garantizar |
|---|---|---|
| **Es una foto** (§3) | Lo que se imprimió o se acordó | Nada: por definición no se actualiza |
| **Rendimiento demostrado** | Un total, un nombre para listar | Reconciliación: algo que compruebe que sigue cuadrando |
| **Aislamiento de cambios** | El precio con el que se cerró | Que el original pueda cambiar sin afectar |

**Lo que no vale como razón:** «evita un join». Un join que resuelve un índice es
barato; un dato duplicado sin quien lo reconcilie es una contradicción esperando.

### Los patrones de esquema que aparecen siempre

- **Catálogos.** Tabla con clave estable, no un enum en el código si el negocio los
  edita — y no una tabla si son tres valores que nunca cambian. La pregunta:
  ¿quién los añade, un programador o un usuario?
- **Jerarquías** (categorías, organigramas). `parent_id` es simple y necesita
  consultas recursivas; una ruta materializada (`/1/7/23/`) es rápida de leer y
  cara de mover. Elige según si se lee más o se reordena más.
- **Relaciones N a N**: tabla intermedia con clave primaria compuesta y, si la
  relación tiene atributos propios (rol, fecha de alta), es una entidad con nombre
  propio, no una tabla técnica.
- **Datos temporales / histórico**: si hay que responder «¿cuánto valía esto en
  marzo?», el modelo necesita **validez temporal** (`válido_desde`, `válido_hasta`)
  o una tabla de hechos. Añadirlo después obliga a inventar el pasado.
- **Atributos variables**: `jsonb` en una columna. **No** un esquema entidad-
  atributo-valor: parece flexible y convierte cada consulta en una pesadilla sin
  ningún constraint. Y lo que se filtra o se agrega, columna.
- **Estado de máquina**: una columna con `CHECK`, y las transiciones válidas en un
  solo sitio (`dominio-y-consistencia.md` §4).

### PostgreSQL 17/18 y búsqueda léxica (BM25)
- **`uuidv7()` nativo (PG 18):** evita fragmentación B-tree sin extensión ni
  generación en app; como expone el instante de alta, **conserva un ID público opaco**
  cuando el momento de creación sea sensible.
- **`OLD` / `NEW` en `RETURNING` (PG 18):** auditoría y validación de transiciones en 1 RTT.
- **Columnas generadas `VIRTUAL` por defecto (PG 18):** cero disco y cero coste de
  escritura; seguir rechazándolas si llegan en `PATCH`.
- **`JSON_TABLE()` (PG 17):** proyecta `jsonb` como filas/columnas relacionales en
  SQL para reportes o integraciones de solo lectura sin bajar el blob al backend.
- **Checksums activados por defecto en `initdb` (PG 18):** detección temprana de
  corrupción silenciosa sin configuración extra.
- **Búsqueda BM25 — alerta de licencia:** **ParadeDB `pg_search` es AGPL-3.0**.
  Valida compatibilidad legal antes de empaquetarlo en un producto comercial/SaaS;
  si no procede, usa `tsvector` + `pg_trgm` nativos de PostgreSQL.

---

## 12. La regla que engloba a todas

> **En una plataforma que maneja dinero, el hueco se declara, no se rellena.**

Un dato que no se pudo obtener no se sustituye por cero, ni por el último valor
conocido sin decirlo, ni por una estimación. Se marca como ausente y la pantalla
lo dice. Una cifra equivocada con buena presentación es peor que un error visible,
porque se usa para decidir.
