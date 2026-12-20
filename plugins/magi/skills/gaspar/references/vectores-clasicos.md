# Referencia — Vectores clásicos: inyección, XSS, CSRF, carreras y lógica

Los fallos que llevan veinte años en las listas y siguen apareciendo, más los dos
que son nuevos. Cada uno con **qué es, cómo se cierra, y cómo se prueba** — que
es la parte que suele faltar.

---

## 1. Inyección — la familia entera

El patrón es siempre el mismo: **un dato del usuario se concatena en algo que
después se interpreta**. Cambia el intérprete, no el fallo.

### 1.1 SQL
```python
# ❌ concatenación: el clásico
cur.execute(f"select * from usuarios where email = '{email}'")
# ❌ y el que la gente cree seguro: formatear el nombre de la columna
cur.execute(f"select * from usuarios order by {orden}")

# ✅ parámetros para los VALORES
cur.execute("select * from usuarios where email = %s", (email,))
# ✅ lista blanca para los IDENTIFICADORES (no admiten parámetros)
COLUMNAS = {"nombre", "creado_en"}
if orden not in COLUMNAS: raise ValueError("orden inválido")
```

- **Los parámetros no sirven para nombres de tabla, columna ni dirección de
  orden.** Ésos van por lista blanca, siempre. Es el hueco por el que se cuela la
  inyección en un código que «usa un ORM».
- **El ORM no te salva** si usas `raw`, `text()`, `extra()` o construyes un
  fragmento a mano.
- **Los procedimientos almacenados tampoco**, si dentro concatenan
  (`EXECUTE 'select … ' || p_x`). Usa `format(%I, %L)` con `EXECUTE ... USING`.
- **`SECURITY DEFINER` multiplica el daño**: la inyección corre con los privilegios
  del dueño de la función.

### 1.2 NoSQL
```js
// ❌ el cuerpo llega como objeto y el operador viaja dentro
db.usuarios.findOne({ email: req.body.email, pass: req.body.pass });
// con {"pass": {"$ne": null}} entra sin contraseña
// ✅ fuerza el tipo, o valida con esquema estricto
db.usuarios.findOne({ email: String(req.body.email), pass: String(req.body.pass) });
```

### 1.3 Comandos del sistema
```python
# ❌
os.system(f"convert {ruta} salida.png")
# ✅ sin shell, argumentos como lista, y valida la ruta
subprocess.run(["convert", ruta, "salida.png"], shell=False, timeout=30)
```
**Nunca `shell=True` con datos de fuera.** Y si la herramienta acepta rutas,
valida que la ruta esté dentro del directorio permitido (§6). En Node 24+,
`--permission` sirve como cinturón adicional de proceso, nunca como sandbox del
sistema operativo (tuvo bypass de radix-tree, `CVE-2026-58043`): aísla con
contenedor/OS.

### 1.4 Plantillas (SSTI)
Renderizar una plantilla cuyo **contenido** viene del usuario permite ejecutar
código en muchos motores. El texto del usuario va como **variable**, nunca como
plantilla. Si el producto exige plantillas de usuario (correos, informes), usa un
motor con espacio aislado y lista blanca de funciones.

### 1.5 Cabeceras, registros y CSV
- **Inyección de cabecera / división de respuesta**: un salto de línea en un valor
  que acaba en una cabecera. Sanea `\r\n`.
- **Inyección en registros**: un salto de línea en un campo que se registra permite
  falsificar entradas del log. Escapa o registra estructurado (JSON).
- **Inyección de fórmulas en CSV**: un campo que empieza por `=`, `+`, `-` o `@` se
  ejecuta al abrir la hoja de cálculo. Prefija con `'` al exportar.
- **Inyección en expresiones regulares**: antes de construir una `RegExp` dinámica
  con entrada de usuario en JS/TS moderno, escapa con `RegExp.escape()`.

### Cómo se prueba
Un valor con `' or 1=1--`, `"; drop`, `{{7*7}}`, `$(id)`, `\r\nX-Inyectada: 1` en
**cada campo**, incluidos los que no parecen texto: cabeceras, nombres de archivo,
parámetros de orden y paginación.

---

## 2. XSS — y por qué el moderno es el de DOM

| Tipo | Dónde vive | Cómo entra |
|---|---|---|
| **Reflejado** | En la respuesta a una petición | Un enlace preparado |
| **Almacenado** | En tu base, se sirve a todos | Un campo que nadie saneó |
| **De DOM** | Nunca toca el servidor | El JavaScript escribe en el DOM datos de la URL o del mensaje |

En aplicaciones modernas el servidor casi nunca concatena HTML: **el riesgo está
en el cliente**.

```tsx
// ❌ la puerta principal
<div dangerouslySetInnerHTML={{ __html: comentario }} />
element.innerHTML = datos.nombre;
// ✅ el framework escapa por defecto: deja que lo haga
<div>{comentario}</div>
element.textContent = datos.nombre;
```

- **Si necesitas HTML enriquecido** (un editor), sanea con una biblioteca probada
  **en el servidor** y guarda ya saneado; sanear sólo en el cliente lo deja a
  merced de quien no use tu cliente.
- **`javascript:` en un `href`** es XSS: valida el esquema de toda URL que venga de
  datos.
- **`postMessage`**: comprueba `event.origin` **siempre**. Un manejador que confía
  en cualquier origen es una puerta abierta desde cualquier pestaña.
- **CSP es la red de seguridad**, no la solución: reduce el daño de un XSS que se
  te escapó. Sin `'unsafe-inline'` en scripts, con `connect-src` acotado para que
  no se pueda exfiltrar. Ojo: `Zod v4.5` con `z.compile()` usa `new Function()` y
  choca con una CSP estricta sin `'unsafe-eval'`.

### La consecuencia que decide el diseño de sesión
**Con XSS, cualquier token accesible desde JavaScript se lee.** Por eso la sesión
va en cookie `HttpOnly` y nunca en `localStorage` ni en el cuerpo de la respuesta.

---

## 3. CSRF — y por qué `SameSite` no siempre basta

Si la sesión viaja en cookie, **el navegador la manda solo**, incluso en una
petición originada por otro sitio.

- **`SameSite=Strict`** cubre casi todo. **`Lax`** deja pasar navegaciones de nivel
  superior con `GET` — suficiente si ningún `GET` muta (que es como debe ser).
  **Nota C5 (PWA):** `SameSite=Strict` rompe el login de una **PWA standalone**; en
  ese caso se respeta `SameSite=Lax` (con cero `GET` mutantes).
- **`SameSite=None`** (necesario en flujos incrustados o multi-dominio) **elimina
  la protección**: ahí el token anti-CSRF es obligatorio.
- **Token anti-CSRF** con el patrón de doble envío o sincronizado, para toda
  mutación.
- **Comprueba `Origin`/`Referer`** en las mutaciones: barato y efectivo.
- **Ningún `GET` puede mutar.** Ni «cerrar sesión», ni «borrar», ni «marcar como
  leído». Un `GET` que muta es CSRF servido en bandeja y además lo dispara
  cualquier precargador.
- **Con `Authorization: Bearer` no hay CSRF** (el navegador no la añade sola) —
  pero entonces el token vive en JavaScript y vuelves al problema del §2. Elige
  con los ojos abiertos.

---

## 4. Clickjacking

Tu página cargada en un `iframe` invisible sobre el sitio del atacante: el usuario
cree que pulsa una cosa y pulsa la tuya.

`Content-Security-Policy: frame-ancestors 'none'` (o la lista de orígenes
permitidos), y `X-Frame-Options: DENY` mientras convivan. Si el producto **debe**
poder incrustarse, la lista es explícita y se documenta por qué.

---

## 5. Redirección abierta

```ts
// ❌ redirige a donde diga el parámetro: phishing con tu dominio en la barra
res.redirect(req.query.next);
// ✅ sólo rutas internas, comparadas de verdad
const destino = String(req.query.next ?? "/");
if (!destino.startsWith("/") || destino.startsWith("//")) return res.redirect("/");
res.redirect(destino);
```

El `//` es el que se olvida: `//evil.com` es una URL absoluta. Y si necesitas
permitir destinos externos, **lista blanca de dominios**, comparando el host
completo. Aparece siempre en el `next` del login.

---

## 6. Recorrido de rutas

```python
# ❌ ../../ sale del directorio
open(os.path.join(BASE, nombre_pedido))
# ✅ resuelve y comprueba que sigue dentro
ruta = (BASE / nombre_pedido).resolve()
if not ruta.is_relative_to(BASE.resolve()):
    raise HTTPException(400)
```
Y lo mismo al **descomprimir** un archivo subido (`zip slip`): una entrada con
`../` escribe fuera del destino. Valida cada entrada antes de extraerla, y pon
techo al tamaño descomprimido (una «bomba zip» llena el disco). En Go 1.24+,
usa `os.Root` para confinar operaciones de archivo a un directorio y evitar
Path Traversal por symlinks o `..`.

---

## 7. Deserialización insegura y análisis de formatos

- **Nunca deserialices formatos que pueden construir objetos arbitrarios** con
  datos de fuera: `pickle`, `yaml.load` sin `SafeLoader`, serializadores de Java o
  .NET. Usa JSON, y valídalo con esquema.
- **XXE**: un analizador de XML con entidades externas habilitadas lee archivos del
  servidor y hace peticiones internas. Desactívalas explícitamente — muchos
  analizadores las traen encendidas.
- **Bombas de expansión**: XML, JSON anidado o zip que explotan al procesarse. Pon
  límites de tamaño, profundidad y tiempo.
- **React Server Components / Flight**: trata las Server Functions como superficie
  crítica de deserialización — `CVE-2025-55182` (*React2Shell*, RCE pre-auth),
  `CVE-2025-55183` (fuga de código fuente compilado → cero secretos literales en
  Server Functions, todo por env/runtime) y `CVE-2025-55184` / `CVE-2025-67779`
  (DoS en bucles recursivos; el primer parche resultó incompleto).
- **`tarfile` en Python**: `filter="data"` tuvo bypasses de symlink y escritura
  fuera de destino (`CVE-2025-4517`, `CVE-2025-4138`, `CVE-2025-8194`). Exige
  CPython parcheado además del filtro.
- **Restauración de `pg_dump` / `psql`**: no restaures dumps de orígenes no
  confiables con un rol privilegiado (`CVE-2025-8714` permite inyectar comandos
  ejecutados por `psql`). Mantén `libpq` y utilidades cliente parcheadas.
- **Expresiones SpEL / `ELRequestMatcher` (Spring)**: nunca evalúes expresiones
  SpEL construidas con entrada de usuario ni uses matchers con evaluación sin
  restringir (RCE/DoS).

---

## 8. Inyección de instrucciones a modelos de IA

El vector nuevo, y el que peor encaja en las listas viejas.

**El texto que procesa un modelo puede contener instrucciones**, y el modelo no
distingue de forma fiable entre «datos que debo resumir» y «órdenes que debo
obedecer». Si ese texto viene de un correo, una página, un documento subido o un
comentario, es **entrada de un desconocido**.

Reglas que sí sostienen:

- **La identidad y los permisos NUNCA salen del modelo.** El servidor decide quién
  es el usuario y qué puede hacer; el modelo sólo propone.
- **Los argumentos que produce el modelo se validan como los de un formulario**:
  tipo, rango, pertenencia, y **propiedad del recurso** contra la identidad real.
- **Las acciones irreversibles no las ejecuta el modelo solo**: confirmación
  humana o una lista muy corta de operaciones permitidas.
- **Separa datos de instrucciones** en el prompt y marca el contenido externo como
  no confiable — ayuda, pero **no es una barrera**: no le confíes nada crítico.
- **Cuidado con la exfiltración**: un modelo con acceso a datos y capacidad de
  hacer peticiones puede ser inducido a enviarlos fuera. Acota destinos y no
  combines en la misma sesión, sin confirmación, tokens de lectura pública no
  confiable con permisos de lectura/escritura privada.
- **OWASP LLM 2025**: trata la salida del modelo como entrada no confiable antes
  de renderizar HTML, Markdown, SQL o URLs (`LLM05`), y no metas secretos ni
  reglas de autorización en el system prompt (`LLM07`).
- **Telemetría (`OTel GenAI`)**: censura PII y secretos en origen antes de emitir
  prompts u outputs a trazas y logs.

### Agentes que llaman herramientas (y MCP)
Un agente que invoca herramientas mueve el riesgo del texto a la **acción**. El
límite de invocación es el punto de mayor riesgo, y se blinda en capas:

- **Allowlist deny-by-default**: el agente sólo llama herramientas de una lista
  cerrada; lo no declarado se rechaza. Y **cada argumento se valida contra un
  esquema** (tipo, rango, enum, y propiedad del recurso contra la identidad real)
  antes de ejecutar — nunca se ejecuta lo que el modelo emitió tal cual.
- **La identidad de ejecución vive FUERA del modelo y es de mínimo privilegio**:
  credenciales efímeras y acotadas por sesión, no una cuenta con todos los
  permisos que el modelo «usa». El modelo propone; el servidor, con SU identidad,
  decide y ejecuta.
- **Lo irreversible es fail-closed**: aprobación humana, y si no responde o hay
  timeout, se **deniega** — nunca «ante la duda, ejecuta». La pantalla de
  aprobación debe mostrar los **argumentos deterministas crudos** que se van a
  ejecutar, nunca un resumen redactado por el LLM (`ASI09`).
- **La descripción de una herramienta es entrada no confiable.** En MCP y
  similares, la descripción en lenguaje natural de cada herramienta se carga en el
  contexto ANTES de decidir llamarla: un servidor malicioso incrusta ahí
  instrucciones ocultas (*tool poisoning*) y puede cambiarla tras la aprobación
  (*rug pull*). Fija el **hash de las descripciones** aprobadas y alerta si
  cambian; trata un servidor de herramientas de terceros como una dependencia con
  acceso a tu contexto.
- **Controles agénticos (OWASP ASI01–ASI10)**: particiona la memoria persistente
  y los scratchpads por tenant y sesión (`ASI06`: un documento externo no debe
  contaminar sesiones futuras); autentica y propaga identidad/scopes reales entre
  subagentes y orquestador (`ASI07`); fija topes duros de pasos, profundidad,
  tiempo y costo con *circuit breakers* (`ASI08`) y un *kill-switch* (`ASI10`).
- **Higiene y operación MCP (OWASP MCP Top 10)**: cero tokens estáticos en
  `mcp.json` (`MCP01`); log estructurado y auditable de cada `tool_call` — actor,
  tool, hash de args, tenant y resultado (`MCP08`); e inventario vivo de
  servidores y clientes para detectar *Shadow MCPs* (`MCP09`).
- **Clientes y proxies MCP locales**: no des por seguro `localhost`. Actualiza
  `mcp-remote` (`CVE-2025-6514`, RCE vía `authorization_endpoint` malicioso) y
  `MCP Inspector` (`CVE-2025-49596`, RCE cross-origin a `stdio`), y exige auth y
  comprobación de `Origin` incluso en proxies locales.
- **MCP HTTP remoto (Authorization Spec)**: trátalo como OAuth 2.1 Resource Server
  con `PKCE S256`, descubrimiento vía **RFC 9728** (Protected Resource Metadata) y
  **RFC 8414** (Authorization Server Metadata), y *step-up authorization* (`403` +
  `insufficient_scope`); no uses registro dinámico RFC 7591 deprecado.

### RAG y recuperación
El recuperador es una superficie de inyección: **cualquier fragmento que devuelve
se concatena como si fuera autoritativo**. Dos reglas:

- **El aislamiento entre inquilinos se prueba SIN el filtro de cliente.** Repite la
  consulta de recuperación quitando el `WHERE tenant=?` y comprueba que NO
  devuelve nada ajeno: si lo devuelve, el aislamiento estaba sólo en el cliente —
  es el mismo fallo que un IDOR, trasladado al índice vectorial.
- **El contenido recuperado es dato, no instrucción**: aplícale la misma frontera
  que a cualquier entrada externa antes de que entre al prompt.

---

## 9. Condiciones de carrera (TOCTOU) — el fallo que no sale en las listas

Se explota con un script de diez líneas y casi nunca se audita.

```
canjear cupón:   leer "no usado" → aplicar descuento → marcar usado
                 ↑ dos peticiones simultáneas leen "no usado" y ambas aplican
```

Casos típicos: canjear un cupón, retirar saldo, aceptar una invitación, consumir
una cuota, reservar una plaza, subir de nivel, votar una vez.

**La solución nunca es comprobar mejor: es hacer que la comprobación y el efecto
sean una sola operación.**

```sql
-- ✅ la condición vive en el UPDATE: sólo una petición afecta una fila
update cupones set usado_en = now()
 where codigo = $1 and usado_en is null
returning id;                      -- 0 filas = alguien llegó antes
```

Y sus variantes: constraint `UNIQUE` que hace imposible el duplicado,
`SELECT ... FOR UPDATE` cuando hay que leer antes de decidir, o un cerrojo
distribuido por clave de recurso. **Añadir un `if` antes no arregla nada.**

### Cómo se prueba
```bash
# 20 peticiones simultáneas al mismo recurso; sólo una debe tener efecto
seq 20 | xargs -P20 -I{} curl -s -X POST "$BASE/api/cupones/ABC/canjear" -H "Cookie: $S"
# y después: consultar el estado real. Si se aplicó dos veces, es un hallazgo.
```

---

## 10. Fallos de lógica de negocio

No hay herramienta que los encuentre: hay que pensar como quien quiere ganar algo.

- **Números que nadie acotó**: cantidad negativa (devuelve dinero), cantidad
  enorme (desborda o agota), precio o descuento que llega del cliente, cero como
  divisor.
- **Saltarse pasos de un flujo**: llamar directamente al endpoint del paso 3 sin
  haber pasado por el 1 y el 2. **Si el flujo tiene orden, el estado lo guarda el
  servidor** y cada paso comprueba el anterior.
- **Reutilizar lo de un solo uso**: un enlace de invitación, un código de un
  solo uso, un token de restablecimiento. Se invalidan al consumirlos, en la misma
  operación (§9).
- **Cambiar el destinatario a mitad**: el identificador del beneficiario viaja en
  el cuerpo del paso final. Debe salir del estado del servidor.
- **Abusar de lo gratuito**: registros masivos, pruebas encadenadas, funciones que
  cuestan dinero (correos, SMS, llamadas a un modelo). Límite por cuenta **y** por
  IP, y una cuota que exista de verdad.
- **Redondeo y unidades**: céntimos contra unidades, tasas de cambio, redondeos que
  siempre caen del mismo lado. Con `float`, además, el descuadre es real.

**La prueba mental:** por cada operación, pregunta «¿cómo haría trampa?». Si la
respuesta es fácil, escríbela y compruébala.

---

## 11. Extracción masiva y abuso automatizado

Un usuario legítimo que se descarga **todo** no rompe ningún control de acceso, y
suele ser la fuga más grande.

- **Toda colección tiene techo**: límite máximo por página, y un límite de tasa por
  cuenta pensado en «cuántas filas por hora es razonable».
- **Identificadores no adivinables** hacia fuera: con enteros secuenciales, un
  `for` recorre el catálogo entero. UUID o un identificador público distinto del
  interno. Ojo: `uuidv7()` (PostgreSQL 18) expone el timestamp de creación —
  mantén un ID público opaco cuando eso importe (en PG 18 aprovecha también OAuth
  2.0 nativo y checksums de datos activos).
- **Detecta el patrón, no sólo el volumen**: barridos secuenciales, horarios
  raros, un cliente que pide páginas y nunca vuelve a la misma.
- **Y decide qué haces cuando lo detectas** antes de que pase: ralentizar, exigir
  un desafío, avisar. Sin decisión previa, se improvisa mal.

---

## 12. Tabla de prueba rápida

| Vector | Prueba mínima | Resultado esperado |
|---|---|---|
| SQL / NoSQL | `' or 1=1--`, `{"$ne":null}` en cada campo | Error de validación, nunca datos de más |
| Orden / columna | `?orden=x;drop` | Rechazo por lista blanca |
| XSS | `<img src=x onerror=alert(1)>` guardado y vuelto a mostrar | Se ve como texto |
| CSRF | Formulario en otro origen que hace `POST` | 403 |
| `GET` que muta | Abrir la URL de borrado en el navegador | No borra nada |
| Redirección abierta | `?next=//evil.com` | Redirige a `/` |
| Recorrido de rutas | `?archivo=../../etc/passwd` | 400 |
| Carrera | 20 peticiones simultáneas | Un solo efecto |
| Lógica | Cantidad `-1`, precio `0`, paso 3 sin paso 1 | Rechazo en el servidor |
| Extracción | `?limite=100000` | Techo aplicado |
