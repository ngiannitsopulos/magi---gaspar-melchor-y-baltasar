# Referencia — Verificación adversarial: cómo se demuestra que está cerrado

Esta referencia es la que convierte la skill en algo distinto de una lista de
buenas intenciones. **Un hallazgo sin prueba es una opinión; un fix sin prueba es
una esperanza.**

---

## 1. Las dos preguntas, en este orden

Antes de tocar código, sobre cada hallazgo:

1. **¿Es real?** — Tu primera lectura produce falsos positivos. Un endpoint que
   «no valida el tenant» a lo mejor lo valida tres líneas abajo, o dentro del
   servicio, o en un guard que no viste. **Lee la función completa y sigue la
   cadena hasta la query.**
2. **¿Reproduce?** — Una petición concreta que demuestra el fallo. Si no puedes
   construirla, el hallazgo baja a «sospecha», no a «vulnerabilidad».

Y la simétrica, que es peor y por eso va aparte:

3. **¿Hay algo que PARECE protegido y no lo está?** El falso negativo no aparece
   leyendo: aparece probando.

---

## 2. La regla de oro: no compruebes un permiso llamando

**Si el fallo interno y el permiso denegado son indistinguibles, lo abierto se
lee como cerrado.**

Ejemplos, todos reales:

| Comprobación tentadora | Por qué miente | Qué hacer |
|---|---|---|
| Llamar a una función de base como rol anónimo y ver que falla | Una `SECURITY INVOKER` falla *por dentro* con el mismo código que un EXECUTE denegado | Consultar el catálogo de permisos |
| Aplicar la migración y ver que «corrió bien» | Un `REVOKE` sobre un objeto ajeno emite un **aviso**, no un error | Verificar el privilegio después, y **abortar** si sigue |
| Abrir la app y ver que pide login | Eso prueba una ruta, no las 63 | Petición sin credencial **a cada ruta** |
| Mirar la pestaña Red del navegador | En renderizado en servidor, las llamadas al backend **no salen del navegador** | Log del servidor, o la respuesta del backend directa |
| Ver que el campo llega bien en el cuerpo | Un cast de tipos no valida nada en runtime | Comprobar la forma de la respuesta explícitamente |

Corolario práctico: **verifica contra el estado, no contra el resultado de una
llamada**. El catálogo de permisos, la cabecera devuelta, el contenido del
bundle, la fila de la tabla.

---

## 3. La batería de pruebas — por vector

### Autenticación
```bash
# 1 · Sin credencial → 401 en TODAS. La lista sale del inventario, no de memoria.
while read -r m ruta; do
  c=$(curl -s -o /dev/null -w '%{http_code}' -X "$m" "$BASE$ruta")
  [ "$c" = "401" ] || echo "ABIERTO  $m $ruta → $c"
done < rutas.txt

# 2 · Credencial basura, expirada, y de otro tipo (ticket donde va sesión) → 401
curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer basura" "$BASE/api/algo"

# 3 · Manipulación del token: alg:none, firma vacía, payload cambiado con la
#     firma original, HMAC con clave de diccionario → 401 los cuatro
```
**Lo que se busca:** cualquier código distinto de 401. Un 500 también es un
hallazgo (fallo no controlado en el camino de autenticación).

### Autorización horizontal (IDOR) — exige DOS cuentas
```bash
# Cuenta A crea un recurso; cuenta B intenta leerlo, editarlo y borrarlo.
ID=$(curl -s -X POST "$BASE/api/facturas" -H "Cookie: $A" -d '{...}' | jq -r .id)
for m in GET PATCH DELETE; do
  echo "$m → $(curl -s -o /dev/null -w '%{http_code}' -X $m "$BASE/api/facturas/$ID" -H "Cookie: $B")"
done
```
**Lo que se busca:** `404` en las tres. Un `403` es un fix a medias (confirma que
el recurso existe). Un `200` es crítico.

Y crúzalo en las cuatro dimensiones, no sólo en tenant:

| Dimensión | Prueba |
|---|---|
| Tenant | B del tenant 2 pide el recurso del tenant 1 |
| Rol | Operador pide el recurso de otro operador del mismo tenant |
| Propiedad | Usuario pide el recurso de su compañero |
| Estado | Se pide un recurso borrado suavemente o desactivado |

### Autorización vertical (escalada)
```bash
# Un usuario normal intenta ponerse admin por el PATCH de su propio perfil
curl -s -X PATCH "$BASE/api/usuarios/me" -H "Cookie: $NORMAL" \
     -d '{"nombre":"x","role":"admin","tenant_id":"otro","is_active":true}'
# Después: RELEER el registro. Que la respuesta sea 200 no dice qué se guardó.
```
**Lo que se busca:** que `role`, `tenant_id` y las banderas **no hayan cambiado**.
La comprobación es la relectura, no el código de estado.

### Límites de tasa
```bash
# 12 intentos fallidos seguidos: tiene que aparecer un 429
for i in $(seq 1 12); do
  curl -s -o /dev/null -w '%{http_code} ' -X POST "$BASE/auth/login" \
       -d '{"email":"a@b.c","password":"mal"}'
done; echo
```
**Lo que se busca:** que corte, y **que siga cortando sin el almacén compartido**
(apaga la variable de entorno y repite). También: que un 403 por estado de cuenta
**no limpie** el contador.

### Superficie y cabeceras
```bash
curl -sI "$BASE/" | grep -iE 'strict-transport|content-security|x-content-type|referrer|permissions|x-frame'
# CORS: origen inventado y origen que contiene al legítimo como subcadena
curl -sI -H "Origin: https://evil.com" "$BASE/api/algo" | grep -i access-control-allow-origin
curl -sI -H "Origin: https://app.midominio.com.evil.com" "$BASE/api/algo" | grep -i access-control-allow-origin
```

### Normalización HTTP y bypass de routers
Prueba rutas protegidas variando la forma de la petición; todas deben responder
`401` igual que la ruta canónica (un `200` o `404` distinto delata desincronización
entre middleware y router):
```bash
# 1 · Cabecera interna de Next.js (CVE-2025-29927): el proxy debe hacer stripping
curl -s -o /dev/null -w '%{http_code}\n' -H "x-middleware-subrequest: middleware:middleware:middleware:middleware:middleware" "$BASE/admin"
# 2 · Trailing slash y doble codificación (NestJS+Fastify, Spring EndpointRequest, Hono)
for p in "/api/admin/" "/api/admin%2F" "/api/admin%252F" "/api//admin" "/api/./admin"; do
  echo "$p → $(curl -s -o /dev/null -w '%{http_code}' --path-as-is "$BASE$p")"
done
# 3 · Host malformado ("BadHost", Starlette CVE-2026-48710 → FastAPI y MCP Python)
curl -s -o /dev/null -w '%{http_code}\n' -H "Host: evil.com/x?y#z" "$BASE/api/admin"
```
- En **Starlette / FastAPI / MCP Python**: exige `TrustedHostMiddleware` y
  Starlette parcheado, verifica límites de campos/tamaño también en
  `application/x-www-form-urlencoded` (`CVE-2026-54283`) y que `HTTPEndpoint`
  declare `methods=` (sin mapear verbos en minúsculas a métodos internos).
- En **Spring Boot**: comprueba que ningún **actuator** quede expuesto y prueba
  `EndpointRequest`/`PathRequest` con *trailing slash*.

### Lo que llegó al navegador
```bash
grep -rc "MI_SECRETO" .next/static/ dist/ build/ 2>/dev/null     # esperado: 0
grep -roE "https?://[a-zA-Z0-9._-]+" dist/ | sort -u             # ¿qué hosts se publicaron?
```

### Capa de datos
Las cinco consultas de `baas-y-datos.md` §8, con su respuesta esperada escrita al
lado.

---

## 4. Dónde probar y stack DAST legítimo

- **Producción sólo lo no destructivo**: peticiones sin credencial, cabeceras,
  lectura del bundle. Nada que escriba, borre o consuma cuota.
- **Todo lo demás en un entorno de pruebas con datos sintéticos**: las dos
  cuentas, el mass-assignment, el rate limit, las subidas, SSRF.
- **Un entorno de staging es un banco de pruebas válido, y no dice nada sobre el
  estado de producción.** Si el hallazgo se verificó en staging, el informe lo
  dice con esas palabras. Confundirlos es reportar como cerrado algo que sigue
  abierto donde importa.
- **Sin autorización explícita del dueño, no se prueba contra un sistema ajeno.**

### Stack DAST recomendado (determinista primero, IA opcional después)
| Capa | Herramienta | Licencia | Dónde corre |
|---|---|---|---|
| **Base determinista en CI** | **`Nuclei`** (templates propios + OWASP/CVEs) + tests de integración negativos cross-tenant | `MIT` | CI / PR |
| **Inspección / DAST interactivo** | **`Caido`** u **`OWASP ZAP`** | Comercial/Free · `Apache-2.0` | Staging |
| **Complemento IA opcional** | **`Shannon`** (CLI local) o **`PentestGPT`** (si se requiere `MIT`) | `AGPL-3.0` · `MIT` | Solo staging aislado con datos sintéticos |

- **Prohibido** correr agentes ofensivos (IA o escáneres intrusivos) contra
  producción.
- **Prohibido** instalar forks no mantenidos de herramientas dadas de baja.

---

## 5. Recibo HTTP literal obligatorio y prueba de regresión

**Prohibido marcar un hallazgo crítico o alto** (IDOR, bypass de auth, fuga
cross-tenant, XSS, CORS) como «corregido» o «verificado» sin **evidencia literal
reproducible**:
- el *request* y *response* HTTP exactos (código de estado, cabeceras relevantes
  y cuerpo/fragmento redactado solo de secretos reales), **o**
- un **test de regresión automatizado** que falle antes del fix y pase después.

Una frase como «se revisó el código», «parece cerrado» o «el middleware lo cubre»
**no cierra un hallazgo**.

Un fix de seguridad sin test se vuelve a abrir. Cada fix cerrado deja **una
prueba automatizada** que falla si alguien deshace el cambio:

```ts
it("no deja leer la factura de otro dueño", async () => {
  const factura = await crearFacturaComo(usuarioA);
  const res = await pedirComo(usuarioB, `/api/facturas/${factura.id}`);
  expect(res.status).toBe(404);          // 404, no 403
});

it("ignora role y tenant_id en el PATCH de perfil", async () => {
  await patchComo(usuarioNormal, "/api/usuarios/me", { role: "admin" });
  const yo = await leerComo(usuarioNormal, "/api/usuarios/me");
  expect(yo.role).toBe("lector");        // se relee, no se cree la respuesta
});
```

Y para las invariantes que viven en la base, la prueba es **una consulta al
catálogo que aborta** (`baas-y-datos.md` §3).

**El inventario de rutas también es un test.** Una prueba que recorre las rutas
descubiertas y exige 401 sin credencial convierte «me acordé de proteger la
nueva» en algo que el pipeline garantiza.

---

## 6. Verificar el fix sin romper la aplicación

Después de cada lote, antes de seguir:

1. **Typecheck y linter del proyecto** — no los tuyos, los suyos.
2. **La suite de tests**, o al menos la del módulo tocado.
3. **El camino feliz, a mano.** Cerrar un endpoint que la propia aplicación
   usaba es el modo más común de causar un incidente arreglando otro. Si el fix
   toca autenticación, prueba **iniciar sesión** de verdad.
4. **Y busca a quién más le importaba ese permiso**: un cron, un worker, un
   webhook, otra aplicación del mismo dueño. Lo que entraba con la clave que
   acabas de revocar deja de entrar.

---

## 7. El informe — formato

Cuatro bloques. Cada hallazgo cerrado lleva **cómo se demostró**, y esa columna
no admite «se revisó el código» ni resúmenes vagos: exige **recibo HTTP literal**
(request + response exactos) o **test de regresión** que fallaba antes y pasa
después.

```markdown
## Cerrado
| # | Hallazgo | Sev | Fix | Prueba |
|---|---|---|---|---|
| 1 | `/api/facturas/:id` no cotejaba el dueño (IDOR) | Crítico | filtro plegado en la query + 404 | cuenta B → 404 en GET/PATCH/DELETE; test `facturas.idor.spec` |
| 2 | Clave del proveedor en el bundle | Crítico | se retiró el prefijo; el navegador ya no habla con el proveedor | `grep` en `dist/` → 0 apariciones |

## Diferido, con razón
| # | Hallazgo | Sev | Por qué | Plan | Riesgo mientras tanto |
|---|---|---|---|---|---|
| 3 | Clave de firma y de cifrado son la misma | Alto | separarlas exige re-cifrar lo guardado | ventana coordinada, migración con doble lectura | una fuga compromete ambos dominios |

## Acciones del dueño (no-código)
- Rotar `X` (fue visible en el bundle hasta el despliegue N).
- Restringir los permisos de la API key del proveedor a sólo lectura.
- Cerrar el bucket desde el panel: el `REVOKE` no aplica, el objeto es de otro rol.

## Inventario de rutas
(la tabla completa, que es el punto de partida de la próxima auditoría)
```

**Y una frase honesta al final**: qué quedó sin verificar y por qué. «No se probó
la subida de archivos porque no hay entorno de pruebas» es un resultado útil.
«Todo seguro» sin esa frase no lo es.

---

## 8. Los errores de juicio que arruinan un pase

- **Declarar cerrado lo que no se probó.** Va en «sin verificar».
- **Reportar ruido.** Cada falso positivo cuesta tiempo y arriesga un fix
  innecesario en código que funcionaba. Verifica antes de escribir.
- **Arreglar el síntoma.** Si la firma del webhook no coincide, la causa es que
  algo reserializa el cuerpo — no que haya que dejar de verificar.
- **Tocar lo deliberado.** Un comentario que explica por qué algo *parece* un bug
  suele saber algo que tú no. Entiende el trade-off antes.
- **Encadenar diagnósticos sin comprobar el anterior.** Si tu primera hipótesis
  no explica un hecho conocido («¿por qué funcionaba antes?»), es falsa: no la
  parchees, cámbiala.
- **Publicar el vector antes del parche.** El detalle de lo que sigue abierto va
  al informe del dueño, no a un commit público.
