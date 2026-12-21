# Referencia — Superficie HTTP, límites de tasa, terceros y entrada

Todo lo que un desconocido puede tocar desde internet sin haberse autenticado
todavía, más lo que entra desde fuera sin ser una persona.

---

## 1. Rate limiting — dónde, cómo, y el error que lo vuelve decorativo

**Siempre hay que tener límite de tasa donde haga falta.** «Donde haga falta» es,
como mínimo:

| Superficie | Por qué |
|---|---|
| Login / segundo factor / refresh | Fuerza bruta y relleno de credenciales |
| Registro, invitaciones, recuperación | Amplificación de correo y enumeración |
| Cualquier ruta que mande correo o SMS | Cuesta dinero y quema reputación |
| Endpoints costosos (informes, exportar, IA) | Agotamiento de recursos |
| Endpoints que consumen cuota de un tercero | Un abusivo deja al resto sin servicio |
| Subida de archivos | Almacenamiento y CPU |

### Por IP **y** por identidad
Sólo por IP: un atacante con muchas IPs pasa. Sólo por cuenta: se enumera con una
IP contra muchas cuentas. Cuenta las dos y corta si cualquiera de las dos se
pasa.

### El contador es atómico o es una carrera
```ts
// ❌ leer, sumar, escribir — dos peticiones simultáneas leen el mismo valor
const n = await cache.get(k); await cache.set(k, n + 1);

// ✅ INCR + EXPIRE ... NX en un MULTI: una sola operación
const [n] = await redis.multi().incr(k).expire(k, ventana, "NX").exec();
```
Aflojar el techo exactamente cuando alguien está empujando es el peor momento
posible.

### El límite NO puede depender de un servicio opcional
Si el almacén compartido es opcional (una variable de entorno que puede faltar),
el límite tiene que existir igual: **cuenta en el almacén compartido y también en
memoria del proceso, y corta si cualquiera de los dos se pasa**.

- El almacén compartido hace que el techo sea común a todas las réplicas.
- El contador en memoria es lo que mantiene **un** techo cuando ese almacén no
  está.

Un límite que desaparece con una variable de entorno es peor que uno que se
duplica con las réplicas, **porque nadie se entera de que se fue**. No
«simplifiques» esto a un solo contador.

### Y la respuesta
`429` con `Retry-After`. Backoff exponencial en los reintentos legítimos. Y el
bloqueo por cuenta **no debe convertirse en una denegación de servicio contra el
usuario**: prefiere ralentizar (backoff creciente) antes que bloquear duro, o
exige un segundo factor tras N fallos.

---

## 2. La IP detrás de un proxy

`X-Forwarded-For` la manda el cliente. Detrás de un proxy que la reescribe, es
fiable; sin proxy, **cualquiera se pone la IP que quiera y evade el límite**.

```python
# ✅ configuración explícita, no adivinanza
TRUSTED_PROXIES = int(os.getenv("TRUSTED_PROXY_HOPS", "0"))
def client_ip(req):
    if TRUSTED_PROXIES == 0:
        return req.client.host              # sin proxy: la de la conexión
    xff = req.headers.get("x-forwarded-for", "").split(",")
    return xff[-TRUSTED_PROXIES].strip()    # cuenta desde la DERECHA
```
Contar desde la izquierda es el bug clásico: la parte izquierda la escribe el
atacante.

---

## 3. CORS — la lista es blanca, y se compara entera

```ts
// ❌ refleja el origen: cualquiera pasa
res.setHeader("Access-Control-Allow-Origin", req.headers.origin);
// ❌ match por subcadena: mi-app.com.evil.com contiene "mi-app.com"
if (origin.includes("mi-app.com")) { ... }

// ✅ comparación exacta contra una lista
const PERMITIDOS = new Set(["https://app.midominio.com"]);
if (PERMITIDOS.has(origin)) res.setHeader("Access-Control-Allow-Origin", origin);
```

- `Allow-Credentials: true` **es incompatible** con `Allow-Origin: *`. Si necesitas
  cookies cross-origin, la lista es obligatoria.
- Limita métodos y cabeceras a lo que de verdad se usa.
- **Un rechazo cross-origin es una barrera, no un bug.** Si al probar desde fuera
  «no funciona», eso es la barrera haciendo su trabajo: prueba desde el origen
  legítimo, no la quites.

---

## 4. CSP y cabeceras

```
Content-Security-Policy: default-src 'self';
  script-src 'self';
  style-src 'self' 'unsafe-inline';
  img-src 'self' data: https://<host-de-imagenes-concreto>;
  connect-src 'self' https://<api-concreta>;
  frame-ancestors 'none'; base-uri 'self'; form-action 'self'
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: geolocation=(), camera=(), microphone=()
```

- **`connect-src` con comodín es una ruta de exfiltración**: un XSS puede mandar
  lo que lea a cualquier host. Concreta los destinos.
- **`unsafe-inline` en `script-src`** anula buena parte del valor de la CSP.
  Migrar a nonces/hashes se hace **primero en `Content-Security-Policy-Report-Only`**
  y se promueve cuando los informes están limpios: cambiarlo en caliente rompe la
  aplicación.
- **`frame-ancestors 'none'`** reemplaza a `X-Frame-Options` en navegadores
  modernos; deja ambos mientras convivan.
- Si sirves imágenes o fuentes de un almacenamiento externo, el host va en la
  cabecera **y** el valor tiene que llegar al build. Una CSP que rompe los
  avatares se acaba desactivando entera: mejor precisa que ausente.

---

## 5. Webhooks — fail-closed, idempotentes, y con reloj

Un webhook es un endpoint sin sesión: **la firma ES la autenticación**.

- **Verifica la firma SIEMPRE, con comparación en tiempo constante.** Si el
  secreto no está configurado, **rechaza**; no proceses «mientras tanto».
- **Ventana temporal** (±5 min) contra reenvíos.
- **Idempotencia por id del evento**: guarda los procesados y descarta repetidos.
  Los proveedores reintentan por diseño.
- **Verifica sobre el cuerpo CRUDO**, antes de cualquier parseo o
  reserialización: un `JSON.parse` + `stringify` cambia bytes y rompe la firma —
  y el arreglo perezoso a ese síntoma suele ser dejar de verificar.
- **Responde rápido y procesa aparte**: un webhook lento provoca reintentos que
  multiplican la carga.

---

## 6. Subidas de archivos

- **Tipo real por contenido** (magic bytes), no por la extensión ni por el
  `Content-Type` que manda el cliente.
- **Techo de tamaño** aplicado en el servidor, no sólo en el formulario.
- **Nombre saneado y generado por el servidor** — nunca uses el que llega.
- **Sirve desde un origen que no ejecute**: subdominio aparte, o
  `Content-Disposition: attachment` + `nosniff`.
- **La ruta la decide el servidor** a partir de la identidad (ver
  `baas-y-datos.md` §4).
- **Antivirus** si el archivo va a compartirse entre usuarios.

---

## 7. SSRF — cuando tu servidor hace la petición

Cualquier funcionalidad de «dame una URL y la busco» (importar desde enlace,
previsualizar, avatar por URL, webhook saliente configurable) es SSRF hasta que se
demuestre lo contrario.

- **Lista blanca de esquemas** (`https` y punto).
- **Resuelve el DNS y valida la IP resultante** contra los rangos privados
  (`127/8`, `10/8`, `172.16/12`, `192.168/16`, `169.254/16`, `::1`, `fc00::/7`) —
  validar sólo el nombre no sirve: un dominio puede resolver a `169.254.169.254`.
- **No sigas redirecciones** o revalida la IP en cada salto.
- **Timeout corto y techo de tamaño** en la respuesta.

---

## 8. Validación de entrada

```python
class Entrada(BaseModel):
    model_config = ConfigDict(extra="forbid")     # ✅ rechaza lo no declarado
    email:  EmailStr
    nombre: constr(min_length=1, max_length=120)  # ✅ longitud, no sólo tipo
    rol:    Literal["lector", "editor"]           # ✅ enum, no str
    pagina: conint(ge=1, le=1000) = 1             # ✅ rango
```

- **Lista blanca por defecto**: descartar en silencio un campo desconocido hace
  creer a quien lo mandó que se guardó.
- **Valida más que el tipo**: patrón, longitud máxima, rango, enum. Un `str` sin
  techo es un vector de agotamiento de memoria.
- **Los parámetros que genera un modelo de IA son entrada de un desconocido.** Un
  modelo que decide argumentos de una herramienta puede ser inducido a decidirlos
  mal: valídalos igual que los de un formulario. La identidad **nunca** viene de
  ahí; sale del servidor.
- **Censura los campos sensibles en los errores de validación.** Un error que
  incluye el valor rechazado manda la contraseña en claro al log y a la respuesta.

---

## 9. Errores y logs

- **Al cliente, un mensaje genérico + un identificador de correlación.** El
  detalle (stack, SQL, nombres de tabla) va al log del servidor.
- **Nunca loguees** tokens, contraseñas, cookies, claves ni cuerpos completos de
  peticiones de autenticación.
- **Los logs son un oráculo si se exponen.** Un endpoint de depuración que los
  devuelve es una fuga de todo lo anterior.
- **Registra lo que hace falta para investigar**: quién, qué, cuándo, desde dónde,
  y el resultado. Sin eso, un incidente no se puede reconstruir.

---

## 10. Agotamiento de recursos: la denegación de servicio que no necesita una botnet

No hace falta tráfico masivo. Basta una petición barata de enviar y cara de
procesar. Los cinco clásicos:

- **Cuerpo sin techo.** Un `POST` de 2 GB. Límite de tamaño **en el proxy y en la
  aplicación**, distinto por endpoint.
- **Profundidad y tamaño estructural.** Un JSON de 10 000 niveles, un XML con
  expansión de entidades, un array de un millón de elementos. Límite de
  profundidad, de número de elementos y de tiempo de análisis.
- **ReDoS.** Una expresión regular con retroceso catastrófico
  (`(a+)+$`) sobre una entrada preparada consume CPU exponencialmente. Revisa las
  expresiones que se aplican a datos de fuera; usa motores lineales o pon un
  tiempo máximo.
- **Descompresión.** Un archivo de 1 MB que se expande a 10 GB. Techo del tamaño
  descomprimido y del número de entradas, comprobado **mientras** se extrae.
- **Concurrencia sin tope.** Un endpoint caro que cualquiera puede llamar 500 veces
  a la vez. Tope de concurrencia por cuenta y global, con contador atómico.

Y el multiplicador que se olvida: **lo que amplifica hacia terceros**. Un endpoint
que dispara un correo, un SMS, una llamada a un modelo o una petición a otro
sistema convierte una petición barata tuya en un coste real. Ésos llevan límite de
tasa **y** cuota.

---

## 11. La forma del API cambia la superficie

Cada estilo trae sus propios agujeros. Audita el que tengas:

**REST**
- Cada método de cada ruta es una entrada distinta (`superficie-expuesta` §1 y el
  inventario).
- Los parámetros de paginación, orden y filtro son entrada de usuario: acótalos.

**GraphQL** — la más subestimada
- **Un solo endpoint no es una sola superficie**: cada campo del esquema es un
  permiso. La autorización va **por campo/resolutor**, no en la puerta.
- **Consultas anidadas profundas** son un multiplicador: limita profundidad,
  complejidad y número de nodos; pon coste por campo.
- **Introspección desactivada en producción** si el API no es público: publica tu
  esquema entero, relaciones incluidas.
- **N+1 por diseño**: sin agrupación (dataloader) una consulta anidada se
  convierte en miles de viajes — es a la vez un problema de rendimiento y una
  denegación de servicio barata.
- **Los errores filtran el esquema** si no se sanean.
- **Los lotes de operaciones** permiten miles de intentos de login en una sola
  petición HTTP: tu límite de tasa por petición no los ve. Limita por operación.

**WebSocket / tiempo real**
- **La autenticación se comprueba al conectar Y en cada suscripción.** Una conexión
  autenticada no autoriza a suscribirse a cualquier canal — es el IDOR del tiempo
  real.
- **Vuelve a comprobar el permiso cuando cambia**: una conexión abierta puede
  sobrevivir a la revocación del acceso. Pon caducidad a la conexión.
- **Límite de mensajes por conexión y de conexiones por cuenta**; y comprueba el
  origen en el apretón de manos (no hay política del mismo origen que te proteja).

**Webhooks salientes y funciones que llaman a URLs**: son SSRF (§7) y además una
vía de exfiltración si el destino lo elige el usuario.

**Archivos estáticos y almacenamiento**: un contenedor mal configurado es la fuga
más frecuente que existe, y no pasa por tu código.

---

## 12. Dependencias y cadena de suministro

- `npm audit` / `pip-audit` / `cargo audit` en el pipeline, y **fija las
  versiones** (lockfile commiteado).
- **Las acciones de CI van fijadas por SHA**, no por etiqueta: una etiqueta se
  mueve. Además, declara `permissions:` mínimas explícitas y `persist-credentials: false`
  en el checkout — un compromiso de una acción de terceros (`tj-actions/changed-files`,
  `CVE-2025-30066`) vuelca tokens del workflow si heredan permisos de más.
- **Endurecimiento anti-gusanos npm** (`Shai-Hulud` 1.0/2.0, `CHAINDROP`; classic
  tokens revocados en dic-2025): desactiva scripts de ciclo de vida
  (`ignore-scripts=true` / `strictDepBuilds: true`), activa ventana de enfriamiento
  (`minimumReleaseAge: 1440` en pnpm 11 / `min-release-age` en npm), bloquea
  subdependencias exóticas (`blockExoticSubdeps: true`), publica desde CI con
  **OIDC Trusted Publishing** + provenance (cero `NPM_TOKEN` estáticos; si hace
  falta token, granular ≤90 días con 2FA), y complementa `npm audit` con análisis
  conductual (`Socket`/`OSV`): en zero-days `audit` llega tarde.
- **El secreto de CI tiene el alcance mínimo** y no se expone a los workflows de
  pull requests de forks.
- **Revisa lo que se publica**: un paquete o una imagen que incluya el `.env`, el
  historial de git o claves de prueba.
- **Confusión de dependencias**: si el gestor mezcla el registro privado con el
  público, **gana la versión más alta** — un atacante publica tu paquete interno
  en el registro público con un número mayor y se instala en su lugar. Ancla los
  paquetes internos a su registro por *scope* (`.npmrc`; `--index-url` sin
  `--extra-index-url` para lo privado en pip; mirror único en Maven) y registra de
  forma defensiva los nombres internos en el registro público.
- **Verifica la procedencia con identidad anclada**: un `cosign verify` a secas no
  prueba nada — cualquiera firma. Ancla el emisor OIDC y la identidad del firmante
  (`--certificate-identity-regexp`), y para artefactos propios exige atestación
  SLSA (`slsa-verifier`, `gh attestation verify`) con *gate* fail-closed en el
  pipeline. Parte de **imágenes base endurecidas** — **Docker Hardened Images
  (DHI, Apache 2.0)** o **Distroless** — acompañadas de SBOM (`CycloneDX`) y
  `OpenVEX` para filtrar CVEs realmente alcanzables.
- **Extensión `SPDX` sobre `CycloneDX` (política de licencias OSS fail-closed):**
  al generar el SBOM `CycloneDX` en CI, evalúa las expresiones `SPDX` de todas las
  dependencias (incluidas transitivas) y bloquea automáticamente si incumplen:
  - **Permitidas (OK):** `MIT`, `Apache-2.0`, `BSD-2-Clause`/`BSD-3-Clause`, `ISC`.
  - **Revisión manual obligatoria:** `LGPL-*`, `MPL-2.0`.
  - **Bloqueo automático en SaaS/productos comerciales:** `GPL-*`, `AGPL-*`, `SSPL-*`
    en dependencias transitivas o empaquetadas (salvo excepción legal firmada y
    arquitectura aislada).
- **Integridad de subrecursos (SRI)** en todo script o estilo servido desde un
  tercero (`integrity=` + `crossorigin`): si el CDN se compromete y cambia el
  archivo, el navegador lo rechaza en vez de ejecutarlo. Lo que de verdad importa
  se sirve desde tu propio origen.
