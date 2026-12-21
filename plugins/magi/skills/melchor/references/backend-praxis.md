# Referencia — Praxis del backend

El backend es donde vive la verdad. Todo lo demás la muestra.

---

## 1. Estructura: un módulo por recurso

```
<recurso>/
  <recurso>.controller.ts   traduce HTTP ↔ dominio. Nada más.
  <recurso>.service.ts      la lógica. Aquí está el negocio.
  <recurso>.module.ts       qué expone y qué consume
  <recurso>.spec.ts         las reglas que no se pueden romper
```

- **El controlador no tiene lógica.** Valida la entrada, llama al servicio,
  traduce el resultado a un código HTTP. Si tiene un `if` de negocio, ese `if`
  pertenece al servicio — donde se puede probar sin levantar HTTP.
- **Las dependencias entre módulos van por inyección.** Importas el módulo,
  inyectas el servicio. **Nunca importes el archivo de implementación de un
  vecino**: eso ata dos módulos por dentro y hace imposible mover uno.
- **Lo que se comparte, se exporta explícitamente.** Un módulo declara qué ofrece;
  el resto es privado.

### Añadir un recurso nuevo
Copia la forma completa, aunque el servicio tenga tres líneas. La consistencia
estructural es lo que hace que el siguiente lo encuentre sin preguntar.

---

## 2. Las capas, y la única regla que las sostiene

```
controlador   traduce HTTP ↔ dominio. Sin lógica.
servicio      la lógica de negocio. Sin saber que existe HTTP.
repositorio   el acceso a datos. Sin saber de negocio.
dominio       las entidades y sus invariantes. Sin saber de nada externo.
```

**La regla:** las dependencias apuntan **hacia adentro**. El dominio no importa el
repositorio; el repositorio no importa el controlador. Cuando algo de dentro
necesita algo de fuera (mandar un correo, cobrar), se declara una **interfaz en
el interior** y la implementación vive fuera — es lo que se llama puertos y
adaptadores, y su beneficio real es que **la lógica se puede probar sin levantar
nada**.

No hace falta llevarlo al extremo. La versión pragmática, que sirve en el 95 % de
los proyectos:

- **El servicio no conoce HTTP** — ni `req`, ni `res`, ni códigos de estado. Así
  el mismo servicio lo llama un endpoint, un cron y una prueba.
- **El acceso a datos está detrás de algo con nombre de dominio**
  (`repositorioDePedidos.pendientesDe(cliente)`), no consultas sueltas por todo el
  código. Es lo que permite cambiar una consulta sin buscarla en veinte sitios — y
  lo que hace posible una regla de lint que impida el acceso directo.
- **Lo externo (pasarela, correo, almacenamiento) entra por interfaz.** Cuando el
  proveedor cambie, tocas un archivo.
- **Y no crees una capa que sólo reenvía.** Un repositorio que envuelve el ORM sin
  añadir nada es ceremonia; añade valor o quítalo.

### Sobre separar lecturas de escrituras
Las lecturas de una pantalla rara vez tienen la forma del modelo de dominio. Es
perfectamente legítimo que **las escrituras pasen por el dominio y las lecturas
vayan directas a una consulta optimizada** (o a una vista). No hace falta montar
una arquitectura con nombre para eso: basta reconocer que son dos caminos con
necesidades distintas y no forzarlos al mismo molde.

### Patrón Nubank Engineering (ene 2026) — Optimización Táctica + CQRS Event-Driven Read-Model
Dos fases estrictamente ordenadas para no pagar complejidad distribuida antes de tiempo:
1. **Fase 1 · Táctica (aplicar siempre, sin infraestructura nueva):**
   - **Propagar contexto ya validado** (`tenant`, `user`, `plan`) desde el
     middleware/guard hasta el servicio y el repositorio, en lugar de
     re-consultarlo en cada salto o capa.
   - **Colapsar capas *pass-through*** que no aportan semántica de dominio,
     validación ni frontera de test real.
2. **Fase 2 · Estructural (solo donde se mida dolor real en P90/P99):**
   - Caché persistido activo o *read-model* orientado a eventos (**CQRS**) con
     **fallback síncrono controlado** hacia la fuente primaria.
   - **Dónde sí en BraidOps / monolitos PG 17/18:** métricas y contadores de
     inbox alimentados por webhooks, agregados pesados (`MATERIALIZED VIEW` o
     tabla de proyección en PG + Valkey/Redis) o lecturas sobre integraciones
     externas lentas.
   - **Dónde no:** evitar sobre-ingeniería en CRUDs normales que PG 17/18
     resuelve en milisegundos con un buen índice.

---

## 3. La capa de servicio

- **Una responsabilidad por método.** Si el nombre necesita un «y», son dos.
- **Los métodos reciben lo que necesitan, no la petición.** Un servicio que recibe
  `req` no se puede probar ni reutilizar desde un cron.
- **La identidad entra como parámetro y se usa en la query**, no se consulta de un
  contexto global. Es lo que hace que el aislamiento sea visible en la firma.

```ts
// ✅ la propiedad es parte de la firma: imposible olvidarla al llamar
async obtenerFactura(id: string, duenoId: string): Promise<Factura | null>
```

---

## 4. Fail-closed, siempre

```python
# ❌ si el secreto falta en el despliegue, procesa sin verificar
if WEBHOOK_SECRET:
    verify_signature(req)

# ✅ un fallo de configuración CIERRA
if not WEBHOOK_SECRET:
    raise HTTPException(503, "webhook sin secreto configurado")
verify_signature(req)
```

Un **default inseguro** es peor que un error ruidoso: convierte un error de
despliegue en un compromiso silencioso. Esto aplica a secretos, a banderas de
permiso y a cualquier «mientras tanto dejamos pasar».

**Corolario:** valida la configuración al arrancar y **aborta si falta lo
esencial**. Un proceso que arranca a medias es un incidente diferido.

---

## 5. Idempotencia

Todo lo que puede llegar dos veces necesita una llave natural y un `ON CONFLICT`:

- **Webhooks** — los proveedores reintentan por diseño. Deduplica por el id del
  evento.
- **Importaciones** — un archivo se sube dos veces. Llave por
  `(origen, id_en_el_origen)`.
- **Reintentos del cliente** — un botón que se pulsa dos veces. Llave de
  idempotencia en la cabecera, o un identificador que genera el cliente.

Y **no cambies la llave natural al editar una fila importada**: es lo que hace que
la re-importación reconozca lo que ya está.

---

## 6. Los terceros fallan

- **Timeout en todo I/O externo.** Sin timeout, un tercero lento deja peticiones
  colgadas y agota el pool: el síntoma es «todo va lento», no «el tercero falla».
- **Reintentos con backoff exponencial** y un techo de intentos.
- **Cortacircuitos**: tras N fallos, corta y degrada en vez de martillar.
- **Degradación elegante**: si el servicio auxiliar cae, el camino principal
  sigue. Un fallo externo **nunca** rompe la operación central.

### Y la trampa de agregar varias fuentes
Cuando un valor se compone de N fuentes externas, **todo-o-nada congela el valor
para siempre** ante un fallo permanente de una sola.

```ts
// ❌ una fuente rota deja el total anclado en el último bueno, indefinidamente
if (fallidas.length === 0) anclar(total);

// ✅ distingue "no se pudo leer" de "esta fuente no existe / no aplica"
const ilegibles = fallidas.filter((f) => !esAusenciaEsperada(f));
if (ilegibles.length === 0) anclar(total, { ausentes });
```

**Clasifica por el código que devuelve el proveedor en el cuerpo, no por el
estado HTTP**: muchos responden 200 con un error dentro. Y **declara lo ausente**
en la respuesta, para que la pantalla pueda decirlo en vez de fingir.

---

## 7. Verifica las credenciales de integración al arrancar

El fallo más caro de una credencial mal cargada no es que falle: es que **falle en
silencio**. Un cliente que la parsea en un `try/catch` y sigue «no configurado»
arranca sin ruido, y el síntoma aparece días después en otra pantalla, como un
dato que no cuadra.

Tres comprobaciones, en orden: **que parsee**, **que sea del tipo correcto** (los
parsers aceptan varios tipos de clave por igual) y **que firme** (una clave que
parsea no es necesariamente una clave que firma). Y que el log diga qué llegó
—longitud, primeros caracteres— **sin volcar el secreto**.

El caso arquetípico: la variable contiene la clave **pública** en vez de la
privada. El parser falla, el cliente arranca «sin configurar», y el síntoma
aparece días después como un dato desactualizado en una pantalla que nadie
relaciona con una credencial. Días de diagnóstico por un fallo que el arranque
podía haber gritado en el primer segundo.

**Y normaliza el pegado.** Las plataformas de despliegue aplanan los valores
multilínea: `\n` literales, comillas envolventes, saltos convertidos en espacios,
y base64 sin los marcadores. Los cuatro se recuperan de forma determinista.

---

## 8. Nada bloqueante en el hilo de eventos

- `sleep` síncrono, clientes HTTP síncronos, I/O de disco o un subproceso en un
  manejador asíncrono **bloquean todas las peticiones de ese worker**.
- Trabajo bloqueante inevitable → a un ejecutor.
- Trabajo pesado (informes, exportaciones, procesamiento) → **a una cola**, nunca
  dentro de la petición.

---

## 9. Concurrencia

- **Los topes son atómicos o no son topes.** Un límite de «N simultáneos» con un
  `COUNT` y una comprobación aparte admite uno de más en la ráfaga exacta. Usa un
  contador atómico o un lock.
- **Cierra donde está la verdad.** Si un webhook de «terminado» debe cerrar un
  estado y la fuente de verdad es el proveedor, ciérralo **en el proceso del
  webhook**. Delegarlo a un trabajo de fondo que puede fallar deja el estado
  colgado — un tope fantasma que rechaza operaciones reales.
- **Un cron con un booleano en memoria no es un lock** entre réplicas. Si vas a
  escalar horizontalmente, cámbialo por un lock de base **antes**, no después.

---

## 10. Recursos

Toda conexión (base, caché, socket) se cierra en `finally` o con un gestor de
contexto. Las fugas de conexión no se ven: se manifiestan como una degradación
lenta tras horas de actividad, cuando el pool se agota.

---

## 11. Trabajos programados

- **Idempotentes**: puede correr dos veces.
- **Con solapamiento controlado**: si el anterior sigue vivo, el siguiente no
  entra.
- **Observables**: cuándo corrió, cuánto tardó, qué hizo. Un cron silencioso que
  lleva semanas fallando es indistinguible de uno que funciona.
- **Y con una entrada manual**, para poder forzarlo sin esperar — auditada como
  cualquier otra ruta.

---

## 12. Lo que el backend devuelve

- **La forma de la respuesta es parte del contrato.** Cambiarla es un cambio
  rompedor aunque el código de estado siga siendo 200.
- **Los errores parciales se declaran**: `{ insertados, errores[] }` con el detalle
  por fila es infinitamente mejor que un 500 o un 200 mentiroso.
- **Nunca devuelvas más de lo necesario.** Un objeto de usuario completo en la
  respuesta de otra cosa es una fuga esperando a que alguien mire.
- **Los errores hacia afuera van sanitizados** (sin stack, sin SQL, sin nombres de
  tabla) y hacia adentro completos, unidos por un identificador de correlación.
