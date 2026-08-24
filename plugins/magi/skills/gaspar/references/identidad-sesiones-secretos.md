# Referencia — Identidad, sesiones, segundo factor y secretos

Quién eres, cómo se prueba, y dónde vive lo que no puede filtrarse.

---

## 1. La regla que sostiene todo: los claims NO son autoritativos

El `role`, el `tenant_id` y los permisos se leen de la **base de datos** (o de un
cache derivado de ella), **nunca del payload del token**.

```python
# ✅ El token dice QUIÉN (sub). El QUÉ PUEDE se resuelve contra la base.
def require_role(*roles):
    async def dep(user = Depends(get_current_user)):   # re-lee DB/cache
        if user.role not in roles:                     # role de DB, no del JWT
            raise HTTPException(403)
    return dep
```

Consecuencia: alguien que forje un token con firma válida y payload manipulado
(`role:"admin"`) **no escala privilegios**, porque la autorización no mira el
token.

**Vectores que deben devolver 401, todos:** `alg:none` y sus variantes de
capitalización, firma vacía, payload manipulado con la firma original, HMAC con
clave vacía o de diccionario, confusión de algoritmo (cabecera `RS256` firmada
con HMAC), confusión de tipo (`access` presentado como `refresh`).

---

## 2. El patrón que hay que entender antes de elegir arquitectura de identidad

Éste es, con diferencia, el fallo de arquitectura de identidad más extendido en
aplicaciones que usan un BaaS. Su forma se repite en cualquier plataforma que
delegue la identidad a un servicio que el navegador alcanza directamente.

**La forma:** el navegador se autentica contra el proveedor de identidad del BaaS
usando la clave pública/anónima del proyecto, horneada en el bundle de
JavaScript.

**Por qué es una puerta:** esa clave es pública *porque el código la necesita*.
Con ella, cualquiera pide un token al proveedor, y ese token abre tu API entero.
La clave no está «filtrada» — está **publicada por diseño**, y casi nadie lo lee
así. Los proveedores la documentan como «segura para el cliente», y lo es *sólo*
bajo el supuesto de que RLS es tu única capa de autorización y está bien puesta.

**La generalización:** si el navegador habla directamente con un servicio, la
credencial que necesita para hacerlo **es pública**, y tu superficie de ataque es
la de ese servicio, no la tuya. Todo lo que él acepte, tu sistema lo acepta.

**El rediseño:** que el navegador deje de hablar con el proveedor. El flujo pasa a
ser: formulario → ruta del mismo origen → tu API (que sí tiene la clave, en su
contenedor) → tu API firma su propia credencial → el navegador la guarda en una
cookie. Y tu API **revoca en el acto** la sesión que el proveedor abrió: no queda
ningún token del proveedor vivo.

> Esto **no** significa «no uses un BaaS». Significa: **el emisor de tu sesión
> eres tú**, y el proveedor es un detalle de implementación del backend. Ver
> `baas-y-datos.md` y, para la decisión de arquitectura, la skill
> `melchor`.

---

## 3. Firma asimétrica cuando emisor y verificador son procesos distintos

Si un proceso **emite** la credencial y otro sólo la **verifica** (un API que
firma y un servidor de frontend que valida), la clave privada vive en el que
firma y el otro lleva **sólo la pública**.

Con un HMAC compartido, comprometer el proceso que *sólo verifica* alcanza para
**emitirse la sesión de cualquiera**. Con firma asimétrica, ese mismo compromiso
no permite firmar nada.

```ts
// El API: única pieza con la privada
SESSION_SIGNING_PRIVATE_KEY   // firma
// El servidor de frontend: sólo verifica, sin red
SESSION_SIGNING_PUBLIC_KEY
```

Tres detalles que muerden:

- **Nunca le pongas a la clave privada el prefijo que el build inlinea** (§6).
  Ese prefijo la hornea en el bundle y cualquiera se firma una sesión de
  administrador. **Haz que el arranque falle** si detecta una variable así.
- **Ninguno de los dos procesos arranca sin su clave.** No hay modo degradado:
  «dejar pasar mientras tanto» es la plataforma abierta.
- **Si el contrato del token vive en dos archivos** (uno por proceso), pon una
  prueba que los compare y falle si divergen. Un espejo que se desincroniza es
  un fallo de autenticación en producción.

---

## 4. Credenciales de propósito acotado

Un flujo de segundo factor necesita que el usuario esté a medio autenticar. Eso
es **otra credencial**, no la sesión.

| | Alcance | TTL | Qué autoriza |
|---|---|---|---|
| **Ticket** | la ceremonia de 2FA | 10 min | **sólo** completar el segundo factor |
| **Sesión** | la aplicación | horas | todo lo demás |

- El ticket se emite cuando la contraseña es correcta. **La sesión se emite
  únicamente al completar el segundo factor**, y lleva firmado con cuál se
  completó.
- **Lista cerrada** de qué abre el ticket. Ninguna ruta de negocio lo lleva.
- Un ticket presentado fuera de su alcance devuelve **el mismo 401** que una
  petición sin nada. Un mensaje distinto confirma que el ticket es real.
- Las dos cookies: `HttpOnly` + `Secure` + `SameSite`. Al completar el segundo
  factor, **borra el ticket**.

### Y la puerta que casi siempre queda abierta
**Toda ruta de recuperación de contraseña se salta el segundo factor por
definición.** Convierte «tener acceso al buzón» en «tener la cuenta». Audítala
con esa lente: si tu 2FA es obligatorio, esa ruta lo anula. Si el producto lo
permite, la opción más segura es no tenerla — que el dueño cambie la contraseña
por un canal administrado.

---

## 5. La caché de autorización es una ventana de acceso revocado

Cachear «este usuario es admin y está activo» durante 60 s significa que un
`is_active=false` recién escrito **sigue entrando durante 60 s**.

- Si cacheas la autorización, **toda ruta que cambia privilegios DEBE invalidar
  esa entrada**. Revocar el refresh token no basta: eso impide *renovar*, no el
  acceso vigente ni la entrada cacheada.
- Si verificar es barato (verificar una firma local cuesta microsegundos), **no
  la caches**. Una caché existe para tapar un coste; si el coste desapareció, la
  caché sólo aporta la ventana.

---

## 6. Lo que llega al navegador

**Los sistemas de build inlinean en el bundle el valor de toda variable con
cierto prefijo** (`NEXT_PUBLIC_`, `VITE_`, `REACT_APP_`, `PUBLIC_`), y sólo de
ésas. Es exactamente por ahí por donde se publica la clave del §2.

Antes de poner el prefijo, la pregunta es **si el navegador de verdad necesita
ese valor**. Para una clave de firma, la respuesta convierte la plataforma en
abierta.

**Y el nombre no da la propiedad.** Una variable con prefijo que sólo leen
archivos de servidor **no** acaba en el bundle — el compilador la inlinea sólo
donde se la referencia. Pero eso es frágil: el día que alguien la use en un
componente de cliente, el valor pasa al JavaScript que cualquiera descarga **y
no salta ningún error**. Verifícalo de verdad:

```bash
# ¿Qué variables acabaron REALMENTE en el bundle?
grep -roE "https?://[a-zA-Z0-9._-]+" .next/static/ | sort -u | head
grep -rc "MI_VARIABLE_SOSPECHOSA" .next/static/ dist/ build/ 2>/dev/null
```

Cero apariciones es la prueba. La ausencia del prefijo es la solución de fondo.

---

## 7. Secretos — las cinco reglas

- **Nunca en el body de la respuesta.** Devolver el token en el body anula el
  propósito de la cookie `HttpOnly`: cualquier XSS lo lee. Y el body puede
  inyectarlo una capa intermedia, no sólo el backend — audita ambas.
- **Nunca en `localStorage`.**
- **Nunca en el asunto de un correo.** El asunto es el campo de mayor exposición
  incidental: vistas previas, pantalla de bloqueo, logs de pasarelas.
- **Nunca un default en el repositorio.** `SECRET = getenv("SECRET", "dev_...")`
  convierte un error de configuración en un compromiso silencioso:
  ```python
  SECRET = os.getenv("SECRET", "")
  if not SECRET or SECRET == LEGACY_DEV_DEFAULT:
      raise RuntimeError("SECRET ausente o default — arranque abortado")
  ```
- **Clave de firma ≠ clave de cifrado.** Derivar la clave de cifrado del mismo
  secreto que firma los tokens acopla dos dominios: una fuga compromete ambos, y
  rotar la firma tras un incidente **rompe el descifrado de todo lo guardado**.
  Sepáralas, o derívalas con HKDF con `info` distinto.
  **CUIDADO:** separarlas en producción exige re-cifrar todos los secretos ya
  guardados, en una migración coordinada. Es ventana planificada, no un commit.

### Criptografía correcta
Contraseñas con bcrypt (coste ≥12) o Argon2id. AES-256-GCM con nonce aleatorio de
96 bits. Valores aleatorios con un CSPRNG (`secrets`, `crypto.randomBytes` — no
`random`/`Math.random`). Comparación de firmas en **tiempo constante**.

---

## 8. Comprueba la credencial de integración AL ARRANCAR

El fallo más caro de una credencial mal cargada no es que falle: es que **falle
en silencio**. Un cliente que parsea la clave en un `try/catch` y sigue «no
configurado» arranca sin ruido, y el síntoma aparece días después en otra
pantalla, como un dato que no cuadra.

Tres comprobaciones, en orden:

1. **Que parsee.** Y si no, que el log diga qué llegó (longitud, primeros
   caracteres) **sin volcar el secreto**.
2. **Que sea del tipo correcto.** Los parsers aceptan RSA, EC y Ed25519 por
   igual, pero un cliente que firma con un algoritmo concreto sólo funciona con
   uno. Con otra clave el arranque dice «inicializado» y el fallo aparece después
   como un error de firma que no menciona la causa.
3. **Que FIRME.** Una clave que parsea no es necesariamente una clave que firma.
   Ejercer una firma de juguete cuesta microsegundos y convierte un fallo
   silencioso en runtime en un error legible en el arranque.

**El caso arquetípico:** la variable contiene la clave **pública** en vez de la
privada. Una pública no firma; el parser falla, el cliente arranca «sin
configurar», y el síntoma aparece días después como un dato desactualizado en una
pantalla que nadie relaciona con una credencial. Días de diagnóstico por un fallo
que el arranque podía haber gritado en el primer segundo.

### Normaliza el pegado
Las plataformas de despliegue aplanan los valores multilínea. Medidos uno por uno
contra el parser, éstos son los cuatro que llegan:

| Cómo llega | Se recupera |
|---|---|
| `\n` literales en vez de saltos | sí, reemplazando |
| Envuelto en comillas | sí, quitándolas |
| Saltos convertidos en **espacios** | sí, rearmando el PEM |
| Base64 **sin** los marcadores BEGIN/END | sí, poniéndolos |

Los dos últimos fallan con el mismo error de decodificación, que no dice nada de
la causa. Rearmar el PEM es determinista y no adivina: si lo que llega no es una
clave, el parser la rechaza igual.

Y recuerda: **el valor se lee una vez al arrancar**. Cambiarlo en el panel no
surte efecto hasta reiniciar. Dilo en el mensaje de error.

---

## 9. Oráculos: lo que el sistema confirma sin querer

- **Estado de cuenta evaluado después de autenticar.** Si la contraseña correcta
  da 403 «pendiente» y la incorrecta da 401, le confirmas al atacante que
  adivinó la contraseña aunque el acceso esté bloqueado. Devuelve un 401 genérico
  o evalúa el estado antes de diferenciar. Y **no dejes que la ruta que acaba en
  403 limpie el contador de intentos**.
- **Registro y recuperación**: «este correo no existe» es enumeración. Respuesta
  uniforme, siempre.
- **Diferencias de tiempo**: comparar contraseñas o firmas sin tiempo constante
  filtra información. Y si el camino de «usuario no existe» es más rápido porque
  se salta el hash, iguala el coste.
- **Los logs también son oráculos** si se exponen.

---

## 10. Modelos de autorización: elige uno y que se note

«Tiene permiso» se responde de tres maneras. Mezclarlas sin decidir es cómo
aparecen las reglas contradictorias.

| Modelo | La pregunta que responde | Bueno para | Se rompe cuando |
|---|---|---|---|
| **RBAC** (por rol) | ¿Qué rol tiene? | Equipos internos, pocos perfiles | Aparece «como editor, pero sólo en su departamento» → explosión de roles |
| **ABAC** (por atributos) | ¿Qué dice la política sobre este usuario, este recurso y este contexto? | Reglas ricas (horario, estado, importe) | Nadie sabe ya por qué alguien puede algo |
| **ReBAC** (por relación) | ¿Qué relación hay entre este usuario y este recurso? | Compartir, jerarquías, carpetas, organizaciones | Necesita un almacén de relaciones y consultas de alcance |

Lo que importa más que la elección:

- **El permiso se resuelve en un solo sitio.** Un `puede(usuario, accion, recurso)`
  que todo el mundo llama. Repartir `if rol == 'admin'` por los controladores es
  cómo dos endpoints acaban con reglas distintas para lo mismo.
- **Que sea explicable.** «¿Por qué este usuario puede ver esto?» tiene que tener
  respuesta. Si no la tiene, no puedes auditarlo ni depurarlo.
- **Deniega por defecto.** La ausencia de una regla es un «no», nunca un «sí».
- **Los permisos se comprueban sobre el recurso concreto**, no sobre el tipo.
  «Puede editar facturas» no es «puede editar ESTA factura».
- **Roles de aplicación ≠ roles de base de datos.** No modeles los permisos del
  producto con roles del motor: se vuelve inmanejable y acopla dos ciclos de vida.

---

## 11. OAuth / OIDC: para qué sirve y para qué no

**OAuth 2 es autorización delegada; OIDC es autenticación.** Usar OAuth «para
login» sin la capa de identidad es el origen de una familia entera de fallos.

Lo que hay que hacer bien:

- **Código de autorización con PKCE, siempre** — también en aplicaciones web con
  servidor. El flujo implícito está obsoleto.
- **Valida el `state`** (contra CSRF en el propio flujo) y el `nonce` (contra
  reutilización del token de identidad).
- **Valida el token de identidad de verdad**: firma contra las claves publicadas,
  `iss`, `aud`, `exp`, y `nonce`. Un token de identidad no verificado es un JSON
  que manda cualquiera.
- **Registra las URIs de redirección exactas.** Un comodín en la redirección es una
  toma de cuenta: el código de autorización se entrega en el destino del atacante.
- **El correo verificado no es una identidad.** Enlazar cuentas «porque el correo
  coincide» permite que quien controle un proveedor laxo entre en la cuenta de
  otro. Enlaza por identificador del proveedor, y pide confirmación al enlazar.
- **Y la sesión que emites tras el flujo es TUYA** (§2 y §3): el token del
  proveedor no viaja al navegador ni autoriza tu API.

Si eres tú quien expone un API a terceros: alcances mínimos y con nombre claro,
consentimiento explícito, tokens de corta vida, refresco rotativo, y una pantalla
donde el usuario vea y revoque lo que concedió.

---

## 12. Segundo factor: no todos valen lo mismo

| Factor | Resiste phishing | Notas |
|---|---|---|
| **Passkey / WebAuthn** | **Sí** | Atado al origen: un sitio falso no puede usarlo. Es el objetivo |
| **TOTP** (app) | No | Bueno contra el relleno de credenciales; el usuario puede teclearlo en un sitio falso |
| **Push con número** | Parcial | Mejor que el push de «aprobar/rechazar», que se cansa y aprueba |
| **SMS** | No | Vulnerable al secuestro de línea. Sólo si no hay alternativa |
| **Correo** | No | Es el mismo canal que la recuperación: no es un segundo factor real |

Reglas operativas:

- **Códigos de recuperación**, mostrados una vez, guardados como hash, de un solo
  uso. Sin ellos, perder el dispositivo es perder la cuenta.
- **Inscribir o quitar un factor exige haber cumplido un factor fuerte** hace poco.
  Si con la contraseña se puede desactivar el 2FA, no hay 2FA.
- **Limita la tasa de verificación** del segundo factor: seis dígitos se prueban
  rápido. Y limita también el reenvío de códigos.
- **El código es de un solo uso y caduca**, y se invalida al usarlo — en la misma
  operación que lo consume, no después.
- **Re-autenticación para lo sensible** (cambiar correo, contraseña, factores,
  pagar): la sesión abierta hace ocho horas no prueba que siga siendo la misma
  persona delante.

---

## 13. Contraseñas y sesiones: la práctica actual

**Contraseñas** — la guía moderna invirtió lo que se enseñaba:

- **Longitud mínima generosa** (12+) y **sin reglas de composición**. Obligar a
  «mayúscula, número y símbolo» produce `Password1!` y contraseñas apuntadas.
- **Sin caducidad periódica** salvo indicio de compromiso: sólo empeora las que la
  gente elige.
- **Comprueba contra listas de contraseñas filtradas** al registrarse y al
  cambiarla. Es la medida con más impacto real.
- **Permite pegar y permite gestores.** Bloquearlos empeora la seguridad.
- **Almacenamiento**: Argon2id o bcrypt con coste ≥12. Y un plan para **subir el
  coste**: se re-hashea al iniciar sesión con éxito.

**Sesiones:**

- **Rota el identificador de sesión al iniciar sesión y al elevar privilegios** —
  es lo que cierra la fijación de sesión.
- **Dos vidas, no una**: caducidad absoluta (p. ej. 12 h) y caducidad por
  inactividad. Una sesión sin caducidad absoluta es permanente.
- **Refresco rotativo con detección de reutilización**: si aparece un token de
  refresco ya usado, alguien lo robó — invalida toda la familia y avisa.
- **Lista de sesiones y dispositivos**, con «cerrar sesión en todas partes» que
  **de verdad** invalide del lado del servidor. Borrar la cookie no revoca nada.
- **Al cambiar la contraseña o un factor, revoca el resto de sesiones.** Sin eso,
  una recuperación deja al intruso dentro.
- **Vincula la sesión con moderación**: atarla a la IP rompe a los usuarios
  móviles; a un identificador de dispositivo estable, no.
- **Prefija la cookie de sesión con `__Host-`**: obliga a `Secure`, `Path=/` y
  ningún `Domain`, de modo que un subdominio comprometido no puede sobrescribir la
  cookie del dominio principal (fijación por subdominio). Si necesitas `Domain`,
  al menos `__Secure-`.

---

## 14. Anti-lockout y revocación

- **No permitas quitar al último administrador activo.** Verifica que quede otro
  antes de bajar el rol o desactivar.
- **Al cambiar credenciales o desactivar a alguien, revoca sus sesiones.**
- **Los administradores se promueven por un camino administrado** (una operación
  en la base, un flujo con doble control), **nunca por un endpoint** que un rol
  menor pueda alcanzar por error.
