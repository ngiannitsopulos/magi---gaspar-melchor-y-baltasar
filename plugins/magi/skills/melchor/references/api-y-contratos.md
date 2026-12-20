# Referencia — Diseño de API, contratos y evolución

Un API es lo único de tu sistema que **otros construyen encima**. Por eso su
diseño se juzga distinto: no por lo elegante que sea hoy, sino por **lo bien que
envejece**.

Y ojo: «otros» incluye tu propio frontend. Un contrato interno mal diseñado se
paga igual, sólo que el que se queja está en la mesa de al lado.

---

## 1. Modela recursos, no procedimientos — con una excepción honesta

```
❌ POST /api/getUserOrders        ❌ POST /api/doTheThing
✅ GET  /api/usuarios/:id/pedidos
```

Los recursos con verbos HTTP dan gratis: semántica conocida, cacheabilidad,
idempotencia definida y códigos de estado que significan algo.

**La excepción, y no hay que avergonzarse de ella:** algunas operaciones no son
recursos. «Cancelar», «reintentar», «publicar», «archivar» son **transiciones de
estado**, y forzarlas a un `PATCH` de un campo produce APIs peores y difíciles de
autorizar.

```
✅ POST /api/pedidos/:id/cancelar     ← explícita, autorizable, auditable
🤔 PATCH /api/pedidos/:id {estado:"cancelado"}  ← ¿qué transiciones son válidas?
```

**El criterio:** si la operación tiene reglas propias, efectos secundarios o
permisos distintos del resto del recurso, merece su endpoint. Un `PATCH` genérico
que acepta cualquier transición es además una invitación al mass-assignment.

### Convenciones que evitan discusiones
- **Plural y en minúscula** para colecciones: `/facturas`, `/facturas/:id`.
- **Anidamiento hasta un nivel.** `/clientes/:id/facturas` sí;
  `/clientes/:id/facturas/:fid/lineas/:lid` no — a partir del segundo nivel, el
  identificador ya es único: usa `/lineas/:lid`.
- **Un solo estilo de nombres** en todo el API (`snake_case` o `camelCase`, da
  igual cuál, pero uno).
- **Fechas en ISO 8601 con zona**, siempre. Nunca «dd/mm/yyyy», nunca sin zona.
- **Dinero como cadena decimal o entero de unidades mínimas**, con la moneda al
  lado. **Nunca un número de coma flotante.**

---

## 2. Códigos de estado: los que hay que usar bien

| Código | Cuándo | Error habitual |
|---|---|---|
| `200` | Todo bien, con cuerpo | Devolver 200 con un error dentro |
| `201` | Se creó algo, con `Location` | Usar 200 y que el cliente adivine |
| `202` | Aceptado, se procesa después | Prometer que ya está hecho |
| `204` | Bien, sin cuerpo | Mandar cuerpo igualmente |
| `400` | La petición está mal formada | Usarlo para todo error |
| `401` | No sé quién eres | Confundirlo con 403 |
| `403` | Sé quién eres y no puedes | Usarlo donde revela existencia (usa 404) |
| `404` | No existe, o no es tuyo | — |
| `409` | Conflicto de estado (ya cancelado, versión vieja) | Devolver 400 y perder el significado |
| `422` | Bien formada, pero inválida semánticamente | Devolver 500 por una validación que falta |
| `429` | Límite de tasa, con `Retry-After` | No mandarlo y dejar que reintenten en bucle |
| `5xx` | **Culpa tuya** | Usarlo para errores del usuario: ensucia las alertas |

**Regla:** un 5xx debe significar «hay un bug o una avería». Si tus 500 incluyen
entradas inválidas, el monitoreo deja de servir y alguien puede inflarlo barato.

---

## 3. Un solo formato de error, en todo el API

```json
{
  "type": "https://ejemplo.com/errores/saldo-insuficiente",
  "title": "Saldo insuficiente",
  "status": 409,
  "detail": "La cuenta no tiene fondos para completar la operación.",
  "instance": "/api/transferencias",
  "codigo": "SALDO_INSUFICIENTE",
  "errores": [{ "campo": "monto", "mensaje": "excede el disponible" }],
  "traceId": "01J8Z..."
}
```

- **Un código estable y legible por máquina** (`SALDO_INSUFICIENTE`). El texto es
  para humanos y **puede cambiar**; el código no. Un cliente que distingue errores
  por el texto se rompe con una corrección de estilo.
- **Errores de validación por campo**, para que la interfaz los ponga donde toca.
- **Un identificador de correlación en toda respuesta de error**, que también esté
  en tus registros. Convierte «me dio error» en una búsqueda de un segundo.
- **Nada de internals**: sin stack, sin SQL, sin nombres de tabla.
- **Y errores parciales explícitos** cuando la operación es en lote:
  `{ "insertados": 40, "errores": [{ "fila": 12, "motivo": "..." }] }` es
  infinitamente mejor que un todo-o-nada o un 200 mentiroso.

---

## 4. Paginación: es parte del contrato, no un detalle

```jsonc
// Respuesta de colección — SIEMPRE con envoltorio, nunca un array pelado
{
  "datos": [ /* … */ ],
  "pagina": { "siguiente": "eyJpZCI6...", "limite": 50 }
}
```

- **Nunca devuelvas un array desnudo.** Sin envoltorio no puedes añadir metadatos
  después sin romper a todo el mundo. Es un cambio de una línea hoy y una
  migración de todos los clientes mañana.
- **Cursor por defecto** (estable y de coste constante); `OFFSET` sólo si el
  producto necesita saltar a la página N, y con techo (`baltasar`,
  `complejidad-y-escala.md` §3).
- **Límite con valor por defecto y máximo**, aplicado en el servidor. `?limite=100000`
  se responde con el máximo, no con 100 000 filas.
- **El total es opcional y caro.** Si lo das, di si es exacto o aproximado.
- **Orden explícito y determinista.** Sin desempate único, dos peticiones idénticas
  pueden devolver filas repetidas o saltadas.

**Y páginalo desde el día uno.** Una colección que hoy tiene 12 elementos y mañana
12 000 es el mismo endpoint, y añadir paginación después es un cambio rompedor.

### Filtrar, ordenar, seleccionar
- Filtros con nombres explícitos y **valores validados por lista blanca**.
- `?orden=-creado_en` (prefijo `-` para descendente) contra una **lista blanca de
  campos ordenables** — que además es lo que evita la inyección en el `ORDER BY`.
- Si permites elegir campos (`?campos=id,nombre`), valida también esa lista: es un
  vector de acceso a columnas que no querías exponer.

---

## 5. Idempotencia: que reintentar sea seguro

Las redes fallan **después** de que el servidor procesó. El cliente no puede
distinguir «no llegó» de «llegó y se perdió la respuesta», así que reintenta — y
cobra dos veces.

```http
POST /api/pagos
Idempotency-Key: 7f3c9a2e-...
```

- El servidor guarda `(clave, huella de la petición) → respuesta`, con caducidad.
- **Misma clave y misma petición** → devuelve la respuesta guardada, sin volver a
  ejecutar.
- **Misma clave y petición distinta** → `409`. Es un bug del cliente y hay que
  decírselo, no ejecutar en silencio.
- Obligatorio en todo lo que **cobra, envía o crea algo irreversible**.

**`PUT` y `DELETE` son idempotentes por definición** — y hay que respetarlo:
borrar dos veces devuelve `204`, no `404`. El cliente que reintenta hizo lo
correcto.

---

## 6. Compatibilidad: qué rompe y qué no

Esto se subestima siempre. **Rompe más de lo que parece.**

| Cambio | ¿Rompe? |
|---|---|
| Añadir un campo opcional a la respuesta | No (si los clientes ignoran lo desconocido) |
| Añadir un campo **obligatorio** a la petición | **Sí** |
| Quitar o renombrar un campo | **Sí** |
| Cambiar el tipo (`"12"` → `12`) | **Sí**, aunque «parezca el mismo dato» |
| Añadir un valor a un enum | **Sí, casi siempre** — el cliente hace `switch` y no tiene esa rama |
| Hacer más estricta una validación | **Sí** para quien mandaba lo que antes pasaba |
| Cambiar el orden por defecto | **Sí** en la práctica: alguien depende de él |
| Cambiar un código de estado | **Sí** |
| Cambiar el texto de un error | No — **si** los clientes usan el código (§3) |

**El enum es el que más veces sorprende.** Documenta desde el principio que pueden
aparecer valores nuevos y que hay que tener una rama por defecto; o versiona.

---

## 7. Versionar y retirar

- **La versión va en la ruta** (`/v1/`) para APIs públicas: visible, cacheable,
  fácil de enrutar. Por cabecera es más puro y peor de operar.
- **Versiona el API entero, no cada endpoint.** Un cliente no puede razonar sobre
  cuarenta versiones sueltas.
- **Nueva versión sólo por cambios rompedores** de verdad; lo demás es aditivo.
- **Retirar tiene protocolo**: anuncio con fecha, cabecera `Deprecation`/`Sunset`,
  **medir quién sigue llamando**, avisar a esos, y sólo entonces apagar. Apagar sin
  medir es romper a alguien a ciegas.
- **Si el único cliente es tu frontend y se despliegan juntos**, no necesitas
  versionar: necesitas un contrato tipado y una prueba que falle si divergen. No
  pagues el coste de lo público para algo interno.
- **En stack Java:** Spring Framework 7 / Spring Boot 4 incorporan versionado nativo
  de API REST (path, header, query, media-type) con cabeceras de deprecación.

---

## 8. Cuando tú eres el que llama a un tercero

- **Envuelve al proveedor detrás de una interfaz tuya.** No esparzas su SDK por
  todo el código: cuando cambie —y cambia— tocarás un archivo y no cuarenta.
- **Traduce sus errores a los tuyos** en esa frontera. El resto del sistema no
  debería conocer los códigos de nadie más.
- **Timeout, reintento con backoff y jitter, cortacircuitos.** Siempre.
- **Sus datos son entrada no confiable**: valida la forma de su respuesta igual
  que la de un formulario. Un 200 con otra forma es habitual cuando cambian algo.
- **Guarda lo que necesitas para reconciliar**: su identificador, la marca de
  tiempo, el estado. El día que haya que cuadrar, es la diferencia entre una
  consulta y una llamada a su soporte.

---

## 9. Cuando tú emites webhooks

Serás el tercero de alguien. Devuélvele lo que te gustaría recibir:

- **Firma cada envío** (HMAC sobre el cuerpo crudo + marca de tiempo) y publica
  cómo verificarla.
- **Un identificador de evento estable** para que puedan deduplicar.
- **Reintentos con backoff** y un plazo total documentado.
- **Orden no garantizado**: dilo, y manda una marca de tiempo o un número de
  secuencia para que puedan ordenar.
- **Una página donde el cliente vea los envíos y los reintente.** Es la diferencia
  entre una integración operable y un ticket de soporte cada semana.

### Diseño de servidores MCP propios
- **Pocas herramientas *task-shaped*, no un espejo 1:1 de REST:** usa *namespacing*
  claro y salidas compactas (evita inflar el contexto del agente con JSON crudo).
- **Errores accionables:** explica qué faltó o qué valor esperaba para que el agente
  pueda autocorregirse sin entrar en bucles.
- **`input_examples` junto al JSON Schema:** los ejemplos concretos reducen errores
  de llamada mucho más que descripciones largas.
- **Transporte y autenticación actuales:** **Streamable HTTP** con **OAuth 2.1 + PKCE
  + RFC 9728/8707 + CIMD**. No uses HTTP+SSE legado ni RFC 7591 deprecado.

---

## 10. Documentación que no miente

- **Generada del código o verificada contra él.** Una documentación escrita a mano
  se desincroniza en semanas, y una documentación falsa es peor que ninguna.
- **Con ejemplos reales de petición y respuesta**, incluidos los errores. Lo que la
  gente copia son los ejemplos.
- **Cliente generado** del esquema cuando sea posible: elimina de un plumazo los
  errores de nombres y tipos.
- **Y una prueba de contrato**: que el esquema publicado y lo que el servidor
  devuelve de verdad coincidan, comprobado en el pipeline.

---

## 11. Checklist

- [ ] Las colecciones vienen envueltas, paginadas y con límite máximo.
- [ ] El orden es determinista y por lista blanca de campos.
- [ ] Hay un único formato de error, con código estable e identificador de traza.
- [ ] Ningún 5xx lo provoca una entrada de usuario.
- [ ] Todo lo irreversible acepta clave de idempotencia.
- [ ] Las fechas llevan zona; el dinero no es coma flotante.
- [ ] Ningún cambio rompedor salió sin versión o sin plan de retirada.
- [ ] Los proveedores externos están detrás de una interfaz propia.
- [ ] La documentación se genera o se verifica contra el código.
