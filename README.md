# Magi · Los Reyes Magos

Tres skills para Claude Code que **blindan, ordenan y aceleran** una aplicación
web antes de que salga a producción.

Son tres porque son tres problemas distintos, y llegan antes del estreno con un
regalo cada uno:

| | Skill | Trae |
|---|---|---|
| 🛡️ | **`gaspar`** | **Seguridad.** Que ninguna ruta quede expuesta, y que se pueda demostrar |
| 🏛️ | **`melchor`** | **Arquitectura.** Que cada pieza esté donde puede defenderse, probarse y cambiarse |
| ⚡ | **`baltasar`** | **Optimización.** Que sea rápido hoy y siga siéndolo con diez veces más datos |

> **Lo que las diferencia de una lista de buenas prácticas:** las tres empiezan
> **calibrando el proyecto concreto**. Antes de recomendar nada se preguntan qué
> hay que proteger, qué escala tiene esto, quién lo va a mantener y qué duele hoy.
> Una regla que es excelente en una plataforma pública es un desperdicio en una
> herramienta interna de veinte personas, y al revés.

---

## Instalar

```
/plugin marketplace add ngiannitsopulos/magi---gaspar-melchor-y-baltasar
/plugin install magi@magi
```

El nombre del marketplace y del plugin son los dos `magi` — de ahí `magi@magi`.

Se instalan las tres juntas **a propósito**: se referencian entre sí. `melchor` te
manda a `gaspar` cuando una decisión de arquitectura abre un agujero, y `baltasar`
te manda a `melchor` cuando el cuello de botella es en realidad un corte mal
puesto.

Una vez instaladas, Claude las invoca solo cuando la tarea encaja. También puedes
pedirlas por su nombre:

```
usa magi:gaspar para auditar los endpoints antes de exponer esto
```

---

## Qué hace cada una

### 🛡️ gaspar — seguridad

**La ley:** ninguna ruta se atiende sin haber demostrado quién pregunta **y** que
tiene derecho a *ese recurso concreto*.

Empieza por el **modelo de amenaza** del sistema que tiene delante —qué hay que
proteger, contra quién, cuál es el radio de explosión de cada credencial— y sigue
con la fase que no se puede saltar: **inventariar TODA ruta** por descubrimiento
mecánico, no de memoria. Después audita nueve vectores, **verifica cada hallazgo
adversarialmente** y entrega pruebas, no opiniones.

<details>
<summary>Las ocho referencias</summary>

- `modelo-de-amenaza.md` — las cinco preguntas, calibración, defensa en
  profundidad y su versión falsa
- `inventario-y-endpoints.md` — el barrido por stack, IDOR, mass-assignment,
  guards globales y cómo se rompen
- `identidad-sesiones-secretos.md` — claims no autoritativos, firma asimétrica,
  modelos de permiso, OAuth/OIDC, 2FA, contraseñas y sesiones
- `vectores-clasicos.md` — inyección, XSS, CSRF, recorrido de rutas,
  deserialización, inyección a modelos de IA, seguridad de agentes (MCP) y RAG,
  condiciones de carrera, lógica de negocio
- `superficie-expuesta.md` — límites de tasa, CORS, CSP, webhooks, subidas, SSRF,
  agotamiento de recursos, GraphQL y WebSocket
- `baas-y-datos.md` — RLS que no protege, funciones publicadas por HTTP, grants,
  almacenamiento, migraciones que «corren bien» sin hacer nada
- `datos-personales-y-operacion.md` — minimización, cifrado, retención, registros,
  copias, terceros, detección e incidentes
- `verificacion-adversarial.md` — cómo se demuestra que está cerrado

</details>

**Una idea que te llevas aunque no uses la skill:** nunca compruebes un permiso
*llamando* a la cosa protegida y viendo que falla. Si el fallo interno y el
permiso denegado son indistinguibles, **lo abierto se lee como cerrado**.

### 🏛️ melchor — arquitectura y praxis

**La ley:** la lógica completa la gestiona el backend. El navegador pinta y pide;
no decide, no calcula reglas, y no habla con la base de datos ni con el proveedor
de identidad.

No es purismo: es que la credencial que el navegador necesita para hablar con un
servicio **es pública**, y con ella tu superficie de ataque pasa a ser la de ese
servicio. Y las reglas de negocio que pusiste en el cliente no existen — se saltan
con `curl`.

Pero no es dogmática: tiene un capítulo entero sobre **cuándo sí corresponde** una
RPC en la base o una edge function, y otro sobre cómo **cuestionar lo que ya
existe** sin proponer una reescritura.

<details>
<summary>Las nueve referencias</summary>

- `decisiones-y-tradeoffs.md` — perfil del proyecto, decisiones de una vía vs de
  dos, catálogo de trade-offs, trampas del razonamiento, reintrospección
- `frontera-backend.md` — la frontera, BaaS, RPC, edge functions, pasarela
- `backend-praxis.md` — módulos, capas, fail-closed, idempotencia, terceros
- `dominio-y-consistencia.md` — agregados, transacciones, bandeja de salida,
  máquinas de estado, tiempo, dinero, identificadores
- `datos-y-esquema.md` — constraints, lo declarado vs lo deducido, normalización,
  patrones de esquema, migraciones
- `api-y-contratos.md` — diseño, códigos, errores, paginación, idempotencia,
  compatibilidad, versionado
- `frontend-praxis.md` — atómico, cuatro clases de estado, formularios,
  navegación, sistema de diseño, i18n, accesibilidad
- `contratos-errores-entrega.md` — un cast no es una validación, errores,
  configuración, despliegue
- `calidad-pruebas-y-evolucion.md` — qué probar, pipeline, banderas, deuda,
  nombres, observabilidad

</details>

**Una idea que te llevas:** el error más caro no es elegir mal, es **tratar una
decisión de una vía como si fuera de dos** — y debatir tres días el gestor de
estado mientras el modelo de datos se decide en una tarde sin discutir.

### ⚡ baltasar — optimización

**Dos leyes:** primero se mide; y lo que crece con los datos crece hasta romperse.

Un sistema puede estar rápido hoy y ser O(n) en su camino principal: eso no es
«está bien», es «todavía no le ha pasado». Por eso su entregable son **números
antes y después**, y además **cuál es el próximo techo y a qué volumen llega**.

<details>
<summary>Las seis referencias</summary>

- `medicion.md` — cómo medir cada capa, y los errores de medición que dan
  diagnósticos falsos
- `complejidad-y-escala.md` — órdenes de crecimiento, paginación por cursor,
  joins, índices, precálculo, fan-out, y cómo se acerca una plataforma a O(1)
- `capa-datos.md` — viajes, planes, transacciones y bloqueos, mantenimiento,
  particionado, réplicas, esquema
- `capa-backend.md` — qué se cachea y qué jamás, Redis como estructuras O(1),
  colas y contrapresión, presupuesto de latencia, transporte
- `capa-frontend.md` — estrategias de render, métricas, hidratación, cascadas de
  red, imágenes, bundle, listas
- `percepcion-y-espera.md` — velocidad percibida, el botón muerto, movimiento con
  propósito

</details>

**Una idea que te llevas:** el cuello de botella casi nunca es el que se supone.
Un caso medido: la consulta tardaba 31 ms y el problema eran 13,6 MB viajando por
el cable. Ningún índice habría cambiado nada.

---

## Lo que las tres tienen en común

- **Calibran antes de recomendar.** Cada una abre con una fase que pregunta qué
  sistema es éste, y una frase que después decide todas las prioridades.
- **Cuestionan, no recitan.** Buscan lo específico de tu proyecto, que es donde
  suele estar el problema, no lo que le pasa a todo el mundo.
- **Piden pruebas.** Un hallazgo sin reproducir es una opinión; una optimización
  sin medir es una apuesta.
- **No rompen lo que funciona.** Cambios quirúrgicos, verificados por lotes, y lo
  que exige una ventana coordinada se difiere **con su plan escrito**.
- **Y si lo mejor es «esto ya está bien, no lo toques», ése es el entregable.**

---

## Detalles

**Idioma.** El contenido está en español. Los ejemplos de código usan
identificadores en inglés, como el código real.

**Alcance.** Están escritas para aplicaciones web con backend y base de datos
relacional. Muchos principios valen igual fuera de ahí, pero los ejemplos
concretos asumen ese mundo.

**Stack.** Los ejemplos son de PostgreSQL, TypeScript y Python porque hay que
elegir alguno; las reglas están redactadas para que se trasladen. Cuando algo es
específico de una tecnología, lo dice.

**Contenido.** ~7 300 líneas en 26 archivos. Cada `SKILL.md` es el mapa y carga
sus referencias sólo cuando hacen falta, para no ocupar contexto de más.

## Licencia

MIT. Ver [LICENSE](LICENSE).
