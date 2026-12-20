# Referencia — Inventario de rutas, autorización e IDOR

**Esta es la fase que no se puede saltar.** Todo lo demás de la auditoría puede
hacerse bien y aun así dejar la puerta abierta si una sola ruta quedó sin cubrir.

La regla:

> Ninguna ruta se atiende sin haber demostrado quién pregunta **y** que tiene
> derecho **a ese recurso concreto**.

---

## 1. Enumerar TODAS las rutas (no las que recuerdas)

El error de fondo es auditar las rutas que uno tiene en la cabeza. La superficie
real siempre es mayor. Enumera por **descubrimiento mecánico**, no por memoria.

### Dónde vive una ruta, por familia de stack

| Familia | Dónde buscar |
|---|---|
| Controladores (NestJS, Spring) | Decoradores `@Get/@Post/@Patch/@Delete/@Put` |
| Routers (FastAPI, Express, Flask) | `@app.get`, `@router.post`, `app.use`, `router.METHOD` |
| Filesystem routing (Next, Nuxt, SvelteKit) | `route.ts`/`+server.ts` y **cada método exportado** |
| Frontera de proxy/middleware (Next.js) | `middleware.ts` y **`proxy.ts`** (Next.js 16, corre en Node.js) |
| Server actions / RPC de framework | `"use server"`, funciones exportadas de módulos de acción |
| Funciones del motor de datos | Funciones publicadas por HTTP (RPC), edge functions |
| Servidores y clientes MCP | Configs `mcp.json`, proxies locales y endpoints MCP HTTP (cierra *Shadow MCPs*, `MCP09`) |
| Trabajos y crones | Los que exponen un disparador HTTP manual |
| Operación | Salud, métricas, depuración, admin, migraciones |

```bash
# Ejemplos de barrido — adapta al stack, pero HAZ el barrido
grep -rnE "@(Get|Post|Put|Patch|Delete)\(" src/            # decoradores
grep -rnE "@(app|router)\.(get|post|put|patch|delete)\(" .  # routers
find . -name "route.ts" -o -name "+server.ts" -o -name "proxy.ts" -o -name "middleware.ts"  # filesystem y fronteras
find . -name "mcp.json" -o -name ".mcp.json"                                                # MCP activos (MCP09)
grep -rn "\"use server\"" src/                              # server actions
```

**Cuenta el resultado.** Si tu tabla tiene 40 filas y el barrido da 63, te
faltan 23 — y la vulnerabilidad vive en las que no miraste.

### Las que más se olvidan (revísalas explícitamente)

- **Endpoints de salud y métricas** que devuelven versión, variables o estado
  interno.
- **Rutas de depuración** que alguien dejó tras un incidente.
- **Endpoints muertos o «stub»**: superficie sin función. Un `password-reset` que
  consulta la base sin autenticar y no manda correo es amplificación, consumo del
  pool **y** un oráculo de existencia. Retíralos.
- **Métodos secundarios**: la ruta tiene `GET` protegido y `DELETE` sin proteger.
  Audita **por método**, no por ruta.
- **La proxy/gateway del frontend**: si el navegador llega al backend por un
  reenvío del propio frontend, ese reenvío es una ruta y necesita su propia
  comprobación de origen y de sesión.
- **Lo que sirve archivos**: descargas, avatares, adjuntos.
- **Servidores y clientes MCP activos** (locales y remotos): documenta qué
  servidores conecta cada app o estación, qué credenciales usan y con qué
  alcance (`MCP09`). Todo MCP no inventariado es superficie ciega.

---

## 2. Guards globales: la forma correcta, y cómo se rompen

El patrón correcto es que **la protección sea el default** y abrirla sea
explícito:

```ts
// ✅ el guard es global: una ruta nueva NACE protegida
providers: [
  { provide: APP_GUARD, useClass: AuthGuard },
  { provide: APP_GUARD, useClass: RolesGuard },
]
```

Lo contrario —decorar cada ruta con `@Authenticated()`— falla el día que alguien
añade una y se olvida. Y se olvida.

**Pero un guard global tiene tres modos de romperse, y hay que buscarlos:**

1. **Decoradores que lo saltan.** `@Public()`, `@SkipAuth()`, `@AllowAnonymous()`.
   Enuméralos y justifica cada uso:
   ```bash
   grep -rnE "@(Public|SkipAuth|AllowAnonymous|NoGuard)\(" src/
   ```
2. **Rutas fuera del alcance del guard.** Middleware montado en un prefijo,
   ficheros estáticos, rutas del framework que no pasan por el pipeline.
3. **Credenciales de propósito acotado usadas donde no van.** Si tu sistema emite
   más de un tipo de credencial (una para la ceremonia de segundo factor, otra
   para la sesión), la lista de qué abre cada una tiene que ser **cerrada y
   explícita**:
   ```ts
   // La lista cerrada de lo que un ticket de 2FA puede abrir. Ninguna ruta de
   // negocio la lleva.
   @SoloTicket2FA()   // sólo en /auth/otp/*, /auth/webauthn/*, /auth/2fa/*
   ```
   Y una credencial presentada fuera de su alcance devuelve **el mismo 401** que
   una petición sin nada. Un mensaje distinto le confirma al atacante que su
   ticket es real.

**Ojo con la diferencia entre «quién entra» y «qué se le exige».** Son dos
decoradores distintos y confundirlos deja el candado con la llave adentro: la
ceremonia de segundo factor necesita *entrar* con el ticket **y** que no se le
exija el segundo factor que viene a completar.

---

## 3. IDOR — el fallo más común, y el más barato de cerrar

Un usuario autenticado pide el recurso de otro. Pasa la autenticación sin
problema, porque la autenticación no es la pregunta.

```python
# ❌ dos viajes, y el chequeo se olvida
doc = await db.get(Doc, doc_id)          # +1 RTT sólo para validar
if doc.tenant_id != tenant_id: raise 403  # …a veces

# ✅ propiedad y datos en UNA query. Imposible de olvidar.
doc = (await db.execute(select(Doc).where(
    Doc.id == doc_id, Doc.tenant_id == tenant_id))).scalar_one_or_none()
if doc is None: raise HTTPException(404)   # 404, no 403
```

Cuatro reglas:

- **Pliega el filtro en la query de datos.** El chequeo aparte se olvida; el
  `WHERE` no. Y ahorra un viaje.
- **404, no 403.** Un 403 confirma que el recurso existe.
- **Cuidado con la tolerancia a filas legacy.** `if x.tenant_id is not None`
  deja pasar las filas con tenant nulo a TODOS. Completa el backfill, pon la
  columna `NOT NULL`, quita la excepción.
- **Cruza por rol y por recurso, no sólo por tenant.** Un endpoint puede aislar
  bien el tenant y no el rol (un operador leyendo los tickets de otro operador).
  El aislamiento es multidimensional.

### El helper obligatorio
Generaliza el acceso con propiedad y **prohíbe el acceso directo** con una regla
de lint:

```ts
// Único camino permitido en un controlador
const doc = await this.docs.getScoped(id, req.user.id);
// Prohibido por lint: db.get(Doc, id) / repo.findOne({ id })
```

---

## 4. Mass-assignment — la escalada silenciosa

Un `PATCH` que acepta el objeto entero deja escribir campos que el usuario no
debería tocar.

```ts
// ❌ el cliente decide qué campos existen
await db.update(Usuario).set(req.body).where({ id });   // ...incluido role

// ✅ lista blanca por rol, explícita
const permitidos = esAdmin ? ['nombre','email','role'] : ['nombre','email'];
const patch = Object.fromEntries(
  Object.entries(req.body).filter(([k]) => permitidos.includes(k)),
);
```

Y en el mismo lugar: **las banderas de seguridad sólo se activan, nunca se
desactivan** desde la entrada.

```python
if payload.get("is_demo"):
    user.is_demo = True      # ✅ sólo endurece
# ❌ user.is_demo = payload.get("is_demo")  → un claim la apaga
```

**Los campos derivados no se escriben nunca.** Un total que mantiene un trigger o
una columna generada tiene que **rechazarse con un motivo** si llega en el
`PATCH`, no ignorarse en silencio: quien lo mandó cree que se guardó.

---

## 5. Recursos de terceros compartidos

Si todos los usuarios comparten **una sola cuenta** de una API externa (un bucket,
una cuenta de un proveedor), los endpoints que la usan operan sobre el conjunto
**completo** salvo que filtres. Es cross-tenant por construcción.

El fix es una **tabla de propiedad local** (`recurso_externo_id → dueño`) como
fuente de verdad:

- El **listado** parte de tu base filtrada, no de la API externa.
- El **create** persiste la fila de propiedad antes o junto al recurso externo,
  para que nada quede huérfano.
- El **delete** exige una fila de ese dueño con ese id → 404 si no.
- Los **GET globales que consumen cuota** (catálogos, listas del proveedor) se
  endurecen a roles elevados: una sesión de prueba no debe gastar la cuota.

A medio plazo, credenciales por tenant. Mientras haya una sola cuenta, cualquier
olvido de filtrado es una fuga.

---

## 6. Anti-lockout y consistencia entre implementaciones

- **No permitas quitar al último administrador.** Un tenant sin admin activo es
  irrecuperable sin intervención manual en la base.
- **Al cambiar la contraseña de alguien o desactivarlo, revoca sus sesiones.** Si
  no, una contraseña reseteada deja las sesiones vivas — apropiación silenciosa.
- **Dos endpoints que mutan la misma tabla con controles distintos son una
  trampa**: se explota el débil. Consolida en una capa de servicio común, o haz
  que ambos deleguen ahí. Lo mismo aplica a **la puerta de baja de una entidad**:
  una sola, o las reglas divergen.

---

## 7. La tabla — el entregable

```markdown
| Ruta | Método | Autenticación | Autorización | Prueba |
|---|---|---|---|---|
| /api/facturas          | GET    | sesión       | filtro por dueño en la query | cruzada ✅ |
| /api/facturas/:id      | GET    | sesión       | `WHERE id AND dueño`         | cruzada ✅ |
| /api/facturas/:id      | DELETE | sesión       | `WHERE id AND dueño` + rol   | cruzada ✅ |
| /api/usuarios/:id      | PATCH  | sesión       | rol admin + lista blanca     | escalada ✅ |
| /api/webhooks/pagos    | POST   | firma HMAC   | — (por diseño, fail-closed)  | sin firma → 401 ✅ |
| /api/health            | GET    | ninguna      | — no expone nada interno     | revisado ✅ |
```

Cada fila con «ninguna» en autenticación necesita una frase que lo justifique. Sin
esa frase, es un hallazgo.

**Guarda la tabla en el repositorio.** Es lo que permite que la próxima auditoría
—o el próximo agente— empiece donde ésta terminó en vez de desde cero, y lo que
convierte «añadí un endpoint» en «añadí un endpoint y actualicé su fila».
