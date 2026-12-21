# Referencia — Contratos, errores y entrega

Lo que une las capas, lo que pasa cuando algo se rompe, y lo que hace que un
despliegue no sea un incidente.

---

## 1. Un cast NO es una validación

Este es el error de tipado más caro que hay, porque el compilador te da la razón:

```ts
// ❌ afirma la forma. En runtime no comprueba NADA.
const datos = (await res.json()) as Respuesta;
render(datos.items.length);   // si el cuerpo cambió → crash en el render
```

Un servidor que responde **200 con otra forma** deja el campo indefinido, y el
fallo aparece lejos de la causa. Comprueba la forma en la frontera:

```ts
const cuerpo: unknown = await res.json();
if (!esRespuesta(cuerpo)) throw new Error("forma inesperada de /ruta");
```

Y **comprueba `res.ok` antes de parsear**. Un cliente que sólo mira si hubo
respuesta da por buena una redirección a la pantalla de login: HTML con estado
200, y una operación que nunca llegó al backend.

---

## 2. Una fuente de verdad por dato

Un enum, un mapa de configuración o un conjunto de valores válidos **se define una
vez**. Si tiene que existir en dos sitios (dos lenguajes, dos procesos), sólo hay
dos salidas aceptables:

1. **Uno se genera del otro** (tipos generados desde el esquema, cliente generado
   desde la especificación).
2. **Hay una prueba que los compara y falla si divergen.**

El caso que lo hace obligatorio: si el contrato de una credencial vive en dos
archivos —uno en el proceso que firma, otro en el que verifica—, una
desincronización es un fallo de autenticación en producción. Esa prueba no es
opcional.

---

## 3. Los errores no se tragan

```python
# ❌ el fallo desaparece y deja un dato falso en su lugar
try:    total = calcular()
except: total = 0

# ✅ específico, registrado, y con una decisión
try:
    total = calcular()
except FuenteNoDisponible as e:
    log.warning("fuente caída: %s", e)
    total = None            # ausente ≠ cero
```

- **Captura lo específico**, registra, decide. Un `except` amplio esconde también
  los errores de programación.
- **Ausente no es cero.** En una plataforma con dinero, sustituir un dato que no
  se pudo obtener por un valor «razonable» es una mentira con buena presentación.
- **Nada de curitas.** Desactivar un reintento para tapar un error de validación,
  cachear para tapar una consulta lenta, tragar un error de red: los tres mueven
  el problema de sitio.
- **Separa el error de entrada del fallo de infraestructura** en el manejador
  global. Si son indistinguibles en el monitoreo, un atacante infla las alertas
  barato y enmascara un incidente real. Y un 500 causado por una entrada suele ser
  una validación que falta (debería ser 4xx).

---

## 4. Configuración

- **Se valida al arrancar y el arranque falla si falta lo esencial.** No hay modo
  degradado para un secreto de firma.
- **Ningún default de desarrollo en el repositorio.** `getenv("SECRET",
  "dev_...")` convierte un error de despliegue en un compromiso silencioso.
- **El valor se lee una vez.** Cambiarlo en el panel no surte efecto hasta
  reiniciar — dilo en el mensaje de error, o pasarás días buscando en el sitio
  equivocado.
- **Pero no valides en el build lo que la configuración ya garantiza.** Un `throw`
  en tiempo de compilación por una variable que sólo existe en runtime sólo puede
  romper el despliegue; no puede proteger nada.

---

## 5. Un despliegue no puede echar a nadie

Durante el reinicio del backend, la renovación de sesión falla con **error de red
o 5xx**, no con 401. Un cliente que cierra la sesión ante *cualquier* fallo de
renovación **expulsa a todos los usuarios en cada despliegue**.

| Respuesta | Qué significa | Qué hacer |
|---|---|---|
| 401 / 403 | La sesión ya no vale | Cerrar sesión |
| 5xx / red / timeout | Transitorio | **No tocar la sesión**, reintentar |

Y un endpoint que repuebla el usuario si se perdió pero la sesión sigue viva
recupera de un estado degradado sin obligar a entrar de nuevo.

---

## 6. Contenedores y entrega

- **Fija la versión del runtime** y elígela por lo que el código necesita, no por
  costumbre. Una primitiva criptográfica marcada como experimental en una versión
  y estable en la siguiente es motivo suficiente para subir.
- **Las variables de build y las de runtime son distintas.** Lo que se hornea en
  el bundle se decide al construir; marcarlo como runtime no sirve.
- **Un contexto de build mínimo** (ignora lo que no hace falta) y un
  `.gitignore`/`.dockerignore` que no dejen entrar `.env`, claves ni el historial.
- **Comprueba lo que se publica.** Una imagen o un paquete que incluya secretos de
  prueba es una fuga con fecha.
- **Réplica única cuando hay estado en memoria.** Un cron con un booleano de
  «estoy corriendo» duplica el trabajo con dos réplicas: cámbialo por un lock de
  base **antes** de escalar, no después.

---

## 7. Observabilidad — lo mínimo para no diagnosticar a ciegas

Tres días de diagnóstico por un fallo silencioso valen más que la semana de
instrumentar. Lo mínimo:

- **Registro estructurado** con identificador de correlación por petición.
- **El arranque dice qué se cargó** (integraciones configuradas, versión, migración
  aplicada) sin volcar secretos.
- **Los trabajos programados registran cuándo corrieron y qué hicieron.** Un cron
  silencioso que lleva semanas fallando es indistinguible de uno que funciona.
- **Errores agrupados**, no una lista plana: lo importante es «esto pasa 400 veces
  al día», no un evento.
- **Y algo que mida lo que le importa al negocio**, no sólo CPU: cuántas
  operaciones entraron, cuántas fallaron, cuánto tardó la pantalla principal.

**Sin logs no hay diagnóstico posible.** Si el sistema no puede decirte qué pasó,
cada incidente se investiga leyendo código y adivinando — y las hipótesis
plausibles pero falsas cuestan días.

- **Monitoreo ligero opcional (en reserva para cuando operes varios clientes en producción):** cuando ya no baste revisar logs a mano, sumar **Uptime Kuma** (open-source, 1 clic en Coolify, ~50 MB de RAM; vigila APIs, webs y SSL con alertas a Telegram/WhatsApp antes que el cliente) y **Sentry** (plan gratis) o **GlitchTip** (self-hosted) para capturar excepciones de frontend/backend con stacktrace y usuario exacto. Evitar sobre-ingeniería (Datadog, Prometheus/Grafana manuales, K8s o Jenkins) en equipos chicos o tráfico bajo.

---

## 8. Pruebas: cuáles valen la pena

No busques cobertura; busca **las reglas que no se pueden romper**:

- **Las decisiones de negocio con casos límite** — la agrupación por período, el
  criterio de rango, el cálculo de un total. Ahí es donde una regla tácita se
  vuelve explícita.
- **Los invariantes de seguridad** — que B no lea lo de A, que un `PATCH` no
  escriba el rol. Un fix de seguridad sin prueba se vuelve a abrir.
- **Los contratos espejo** — dos archivos que deben coincidir.
- **Lo que ya se rompió una vez.** Cada incidente deja una prueba.

Y **corre las pruebas del proyecto antes de decir que algo está terminado**. No
las tuyas: las suyas, con sus comandos.

---

## 9. Documentar el bloque de trabajo

Al cerrar un bloque, deja escrito **qué se hizo, qué no, y qué no hay que volver
a hacer**. Un archivo corto por bloque vale más que un documento largo que nadie
mantiene.

Lo que de verdad sirve seis meses después no es la lista de cambios —eso está en
el historial—: es **el porqué de las decisiones raras** y las trampas encontradas.
«Esto parece un bug y no lo es, porque…» es la frase más útil que puedes dejar.
