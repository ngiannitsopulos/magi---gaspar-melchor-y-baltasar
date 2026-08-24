# Referencia — La frontera: qué hace el navegador, qué hace el servidor, qué hace el BaaS

Esta es la decisión de la que dependen todas las demás. Se toma una vez, al
principio, y cambiarla después cuesta un rediseño.

---

## 1. El corte

```
NAVEGADOR                    TU SERVIDOR                   DEPENDENCIAS
─────────                    ───────────                   ────────────
pinta                        autentica                     base de datos
pide                         autoriza                      proveedor de identidad
formatea                     calcula reglas                almacenamiento
anticipa (optimismo)         orquesta                      APIs de terceros
guarda estado de UI          decide                        colas / caché
                             registra
```

La línea del medio es la que importa: **nada de la columna derecha es alcanzable
desde la izquierda**. Ni la base, ni el proveedor de identidad, ni las claves de
terceros.

---

## 2. El BaaS es una dependencia, no la plataforma

Supabase, Firebase y equivalentes ofrecen dos cosas muy distintas, y la confusión
entre ellas es el problema:

| Lo que ofrecen | Qué es realmente | Cómo usarlo |
|---|---|---|
| Postgres gestionado, almacenamiento, colas | **Infraestructura excelente** | Úsala sin reservas, desde el backend |
| SDK de cliente, auth desde el navegador, RLS como autorización | **Un modelo de aplicación** | Aquí está la trampa |

El SDK de cliente es cómodo y **te convierte en cliente grueso**: el navegador
habla con la base, la autorización vive en políticas SQL, y tu backend se vuelve
opcional. Funciona hasta el día que necesitas una regla que las políticas no
expresan, un tercero, una transacción, o auditar quién hizo qué.

**El corte correcto:** usa la infraestructura, tira el modelo. El navegador habla
con tu servidor; tu servidor habla con el BaaS con la credencial de servicio; el
BaaS no publica nada hacia afuera.

### Lo que hay que hacer explícitamente para lograrlo

- **Quitarle a los roles públicos el privilegio sobre las tablas.** Si el motor
  publica HTTP, cada tabla es un endpoint. Revocar de `PUBLIC` no basta: la
  plataforma concede directamente a cada rol.
- **Cerrar cada función del esquema expuesto** en la misma migración que la crea.
- **Retirar la clave anónima del bundle.** Si el navegador ya no habla con el
  BaaS, no la necesita — y mientras esté ahí, cualquiera la tiene.
- **Verificar contra el catálogo de permisos**, nunca llamando (la skill
  `gaspar`, `baas-y-datos.md`, explica por qué llamar miente).

### La autenticación, concretamente

El flujo correcto, y por qué cada salto existe:

```
formulario  →  ruta del MISMO ORIGEN  →  tu backend  →  proveedor de identidad
                (el navegador no                          (la clave vive aquí,
                 sale de tu dominio)                       en tu contenedor)
                                        ↓
                             tu backend firma TU credencial
                                        ↓
                             cookie HttpOnly + SameSite
                                        ↓
                    y revoca en el acto la sesión que el proveedor abrió
```

Ese último paso es el que suele faltar: si el token del proveedor sigue vivo, la
puerta que cerraste sigue abierta por detrás.

---

## 3. La pasarela del frontend (BFF)

Cuando el frontend tiene servidor propio, el navegador no debería conocer la
dirección del backend: llama a una ruta del mismo origen que reenvía.

Ventajas reales: la cookie no cruza dominios, no hay CORS que aflojar, la
dirección del backend no se publica, y hay un solo sitio donde traducir
cookie → cabecera de autorización.

**Tres cosas que muerden:**

1. **Hay DOS capas que pueden filtrar.** Una fuga (el token en el cuerpo de la
   respuesta, un error con demasiado detalle) puede estar en la pasarela y no en
   el backend. Se auditan las dos.
2. **La pasarela responde JSON, nunca una redirección.** Si un middleware
   redirige una llamada de datos a la pantalla de login, el navegador recibe HTML
   con estado 200 y un cliente que sólo mira «¿fue bien?» **da por guardada una
   operación que nunca llegó**. En las rutas de datos: 401/403 con cuerpo JSON.
3. **Que la variable lleve prefijo público no significa que llegue al navegador,
   y que no lo lleve no garantiza que no llegue.** El compilador inlinea el valor
   **donde se lo referencia**. Una variable con prefijo que sólo leen archivos de
   servidor no acaba en el bundle — hasta el día que alguien la usa en un
   componente de cliente, sin ningún error. Compruébalo sobre el bundle
   construido, no sobre el nombre.

---

## 4. Cuándo una RPC en la base es la respuesta correcta

### Sí

**Atomicidad con varias escrituras.** Reservar un número de documento y emitirlo:
si son dos viajes desde el backend, dos peticiones simultáneas pueden llevarse el
mismo número. Dentro de la base es una transacción, y el `UPDATE ... RETURNING`
sobre la fila del contador serializa.

**Agregación.** Una pantalla de resumen que necesita doce cifras de cinco tablas
es **una** llamada a una función que devuelve un árbol JSON, no cinco listados que
el cliente reduce.

**Invariantes que deben cumplirse escriba quien escriba.** Un total que se
mantiene solo, una fecha que no puede quedar inconsistente: eso es un trigger o
una columna generada, y entonces **el API tiene que rechazar con un motivo** si
alguien intenta escribir ese campo — no ignorarlo en silencio, porque quien lo
mandó cree que se guardó.

### No

- Reglas de negocio que cambian a menudo: iterar en la base es caro y arriesgado.
- Cualquier cosa que necesite hablar con un tercero.
- Cualquier cosa que no puedas probar con la suite del proyecto.

### Y siempre

Con su revocación en la misma migración, y verificando contra el catálogo. Una
función `SECURITY DEFINER` alcanzable por el rol anónimo bypasea toda la
seguridad de filas.

---

## 5. Cuándo una edge function es la respuesta correcta

**Sí:** sin estado, latencia crítica, cerca del usuario. Un webhook que verifica
la firma y encola. Una redirección firmada. Una transformación de imagen.

**No:** cuando necesita tu autorización, tu ORM, tus servicios o tu
observabilidad. Reimplementar el guard «en pequeño» es exactamente cómo nacen dos
implementaciones divergentes — y se explota la débil.

**Y si el navegador puede llamarla, es una ruta pública**: entra en el inventario
de rutas y se audita como cualquier otra.

---

## 6. La frontera dentro del propio frontend

En un framework con servidor (Next, Nuxt, SvelteKit) el archivo que lee cookies y
el que se manda al navegador **viven en la misma carpeta**. La única defensa es
declarar la frontera y que el build la haga cumplir:

```ts
import "server-only";          // ✅ el build FALLA si esto llega al cliente
export async function fetchAutenticado(...) { /* reenvía la credencial */ }
```

**El patrón:** cuando un archivo de datos necesita leer la sesión, se marca como
de servidor y **se divide**: los tipos y los helpers puros van a un archivo
hermano que el cliente sí puede importar. Los errores raros de build
(«no se puede usar esto aquí») casi siempre son una división que faltó.

---

## 7. Optimismo de interfaz: cómo se hace sin mentir

El cliente **puede** anticipar el resultado para que la interfaz responda al
instante. Lo que no puede es quedarse con su versión:

- Se pinta el cambio de inmediato.
- Se manda la operación.
- **Si el servidor confirma**, se descarta el optimismo y manda su respuesta.
- **Si falla**, se revierte y se lo dice al usuario — no se deja el estado
  optimista fingiendo que se guardó.

Un patrón útil para ediciones en línea: guardar el cambio local mientras viaja, y
**soltarlo cuando el servidor confirma**. Si el viaje falla, el cambio local
sobrevive para que el usuario no lo pierda — pero la interfaz tiene que decir que
no está guardado.

---

## 8. Checklist de la frontera

- [ ] El cliente no importa ningún SDK de base de datos.
- [ ] Ninguna clave de servicio, firma o proveedor está en el bundle
      (comprobado sobre el bundle construido, no sobre el nombre de la variable).
- [ ] El navegador no llama a ningún host que no sea el propio.
- [ ] Ningún cálculo cuyo resultado importe ocurre sólo en el cliente.
- [ ] Toda función publicada por el motor de datos tiene su revocación.
- [ ] Las rutas de datos de la pasarela responden JSON, nunca 30x.
- [ ] Los archivos de servidor están marcados y divididos de los puros.
- [ ] Cada edge function alcanzable desde fuera está en el inventario de rutas.
