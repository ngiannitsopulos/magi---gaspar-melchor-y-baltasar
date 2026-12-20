# Referencia — Capa de frontend: render, animación, bundle y listas

Lo que hace que una interfaz se sienta instantánea. La lección central: **«se
siente lento» casi nunca es lo que crees — mide antes de optimizar**
(`medicion.md`). Muchas veces es red (viajes), no render; y cuando es render,
suele ser UN componente animado, no «toda la aplicación».

---

## 1. Mide de verdad (no asumas el cuello)

Antes de optimizar cualquier cosa, mide con las APIs del navegador:
- **Long Animation Frames** (`PerformanceObserver` type `long-animation-frame`):
  frames >50ms y su `blockingDuration`. Cero long frames en reposo = el hilo
  principal está sano.
- **Event-loop lag**: `setTimeout(0)` repetido midiendo cuánto se retrasa vs lo
  pedido. Independiente de visibilidad.
- **Navigation/Resource Timing** para TTFB, FCP, y latencia por endpoint.
- **CLS** (layout-shift buffered).

**En SSR/RSC el Network del navegador NO muestra las llamadas al API.** Si la
página se arma en el servidor, ahí solo verás peticiones del framework (`_rsc`,
documentos) — el fetch al backend ocurrió del otro lado. Perseguir un endpoint en
la pestaña Network de una ruta server-rendered es perder el tiempo, y peor: hace
concluir "no se está llamando" cuando sí se llamó. Para esas rutas la evidencia
está en los **logs del contenedor que renderiza**, no en el navegador. Antes de
pedirle a alguien que mire Network, verifica de qué lado se resuelve el dato.

Regla de oro descubierta en la práctica: si el dashboard "se siente lento" pero
los Long Animation Frames en reposo son 0 y el event-loop lag p50 es ~5ms, **el
render NO es el cuello** — es la red (mide la latencia de los endpoints). No
optimices render que ya está sano.

---

## 2. Animaciones — el mayor asesino de rendimiento

### Nunca `setState` por frame
El anti-patrón: un componente decorativo (onda, contador, partículas) que corre
`requestAnimationFrame` y hace `setState` cada frame para re-renderizar. Con N
instancias montadas × 60fps, son cientos de re-renders de React/seg saturando el
hilo principal — el mayor contribuyente al "se siente lento" general.
```tsx
// ❌ setState por frame → re-render de React cada frame × N instancias
const [t, setT] = useState(0);
useEffect(() => { const tick = () => { setT(v => v+0.018); raf = requestAnimationFrame(tick); }; ... }, []);

// ✅ el tiempo vive en un ref; el rAF muta el DOM/atributo por ref, CERO re-render
const tRef = useRef(0);
const pathRef = useRef<SVGPathElement>(null);
useEffect(() => {
  const tick = () => { tRef.current += 0.018; pathRef.current?.setAttribute('d', build(tRef.current)); raf = requestAnimationFrame(tick); };
  ...
}, []);
```
Aplica a cualquier valor que cambia por frame (Three.js: mutar en `useFrame` con
refs, no React state). **`prefers-reduced-motion` (regla dual):** obligatorio con
versión suave en webs públicas y proyectos de terceros/WCAG; en **plataformas
internas propias de Nicoladis** (`plataforma-interna`), prevalece su decisión
explícita de animar siempre sin rama reducida.

### Nada de `filter: blur` animado en rutas, overlays ni subárboles grandes
Animar `filter: blur()` sobre el subárbol de una ruta, un overlay o un contenedor
grande fuerza repintado del árbol completo cada frame — la op más cara del
compositor y causa tironeo al navegar. Quédate con `opacity` + un `translate`
pequeño (solo composita). Un **micro-blur `≤2px`** es aceptable exclusivamente en
micro-elementos hoja (iconos o botones en un crossfade corto).

### Nunca desmontes por reloj lo que tiene una transición
El patrón de "presencia animada" (montar → animar entrada → animar salida →
desmontar) casi siempre se escribe con un `setTimeout` de la misma duración que
la transición CSS. **Parece exacto y es imposible de sincronizar**: son dos
relojes que arrancan en momentos distintos.

- el `setTimeout` empieza a contar en el tick en que el framework pide el cambio;
- la transición CSS arranca cuando el navegador aplica el estilo y compone el
  cuadro SIGUIENTE — ya sale tarde;
- y si el hilo principal está ocupado, arranca más tarde todavía. Al cerrar un
  diálogo lo está siempre: se re-renderiza la pantalla de abajo y suele dispararse
  un refetch en ese mismo instante.

O sea que el elemento **siempre** se arranca del DOM con la transición a medias, y
cuanto más cargada la app, antes. En un velo a pantalla completa con
`backdrop-filter` eso no es un matiz: el compositor suelta de golpe la captura
desenfocada del fondo y el fotograma que queda **se lee como un recorte de la
imagen** — el usuario lo reporta como "se corta la pantalla al cerrar".

```tsx
// ❌ dos relojes que no se pueden sincronizar
setVisible(false);
setTimeout(() => setPresente(false), 120);   // == la duración CSS

// ✅ lo dice el propio elemento cuando terminó
setVisible(false);
nodo.addEventListener('transitionend', (e) => {
  if (e.propertyName !== 'opacity' || e.target !== nodo) return;  // los hijos burbujean
  setPresente(false);
});
const seguro = setTimeout(terminar, DURACION + HOLGURA);  // ver abajo
```

Dos detalles que muerden:
- **Filtra por `propertyName` y por `e.target === nodo`.** Un elemento puede
  transicionar varias propiedades, y las de los hijos burbujean hasta el padre —
  desmontarías con la primera que termine.
- **El `setTimeout` que queda es un SEGURO, no la duración.** `transitionend` no
  llega si `prefers-reduced-motion` deja la duración en 0, si la pestaña está
  oculta y no compone, o si el elemento cae en `display:none`. Dale HOLGURA sobre
  la duración real; clavarlo en el mismo número lo devuelve a ser el reloj que
  corta la transición.

Corolario general: **un componente genérico multiplica el defecto**. Si el
diálogo base de la app tiene esto, el bug aparece en todas las pantallas y se
reporta como "pasa en muchos lados". Se arregla una vez.

### Aísla el estado de alta frecuencia
Un reloj/contador de 1s en el estado raíz de la página re-renderiza TODA la página
cada segundo. Extráelo a un componente hoja con su propio `setInterval` que solo
re-renderiza ese número.

---

## 3. Estados de carga (o la pantalla se congela)

- En frameworks con streaming/RSC (Next App Router), **la falta de un
  `loading.tsx` en una ruta CONGELA la página anterior** al navegar hasta que el
  segmento destino carga — sin ningún feedback. El usuario lo percibe como "se
  queda pegado". Cada ruta navegable necesita su estado de carga.
- **Toda consulta con carga muestra animación** (skeleton/spinner). Nunca dejes un
  hueco en blanco.
- **Recuperación de errores de chunk**: tras un deploy, una pestaña abierta pide
  chunks con hash viejo (404) → `ChunkLoadError`. Recupera recargando UNA vez
  (guard anti-loop). Y recupera HACIA EL DESTINO de la navegación, no al origen:
  App Router cambia la URL DESPUÉS de cargar el chunk, así que un `reload()` ciego
  recarga la página vieja ("me deja en inicio").

---

## 4. No caches datos vivos en el cliente

Mismo principio que backend: una lista viva (un feed en tiempo real) se carga
SIEMPRE fresh. Cachearla por elemento reintroduce bugs (scroll que arranca arriba,
orden stale).
Optimiza la carga en el servidor (menos round-trips, Redis para lo estable), no
cacheando en el cliente lo que debe estar fresco. El estado real llega por
WebSocket; el `refetchOnWindowFocus` global suele ser redundante y provoca
ráfagas de recarga al volver a la pestaña — desactívalo y deja que el WS +
refetch gateado por salud del socket mantengan la frescura.

---

## 5. No inundes de requests al montar

Un "warm-up" que precarga N queries de todos los módulos al montar dispara un
burst de requests concurrentes que satura el pool + RTT — aunque lo difieras con
`requestIdleCallback` (eso retrasa el CUÁNDO, no limita el CUÁNTO). Opciones:
carga on-demand (cada módulo con su loader), o escalona el prefetch (lotes de 3-4
con respiro). Preferir loader visible > prefetch especulativo masivo.

El prefetch que SÍ vale la pena es el **dirigido por INTENCIÓN** (hover/focus sobre
un link o card, o entrada al viewport): precarga ruta + datos solo de lo que el
usuario está a punto de tocar, en la ventana de ~200-300ms antes del click → la
navegación se siente instantánea. En MPAs y landings multi-página, usa la
**Speculation Rules API** (`<script type="speculationrules">`) con
`eagerness: "moderate"` para `prefetch`/`prerender` declarativo sin JS extra. La
regla: prefetch por intención, no barrido masivo al montar. Detalle y patrones en
`percepcion-y-espera.md` §5.

---

## 6. Readiness real, no timers

Para levantar un loader de arranque, espera una señal REAL de que el shell está
listo (auth rehidratada + datos de primer paint) — no un `setTimeout` suelto que
puede levantar el cover sobre una pantalla a medio poblar (el flash "cargó y
recargó"). El flash de arranque suele ser convergencia de: hidratación que pinta
un estado y luego re-renderiza con el real, un `setUser` que escribe una
referencia nueva en cada poll, y el cover que se levanta antes de tiempo — no
"los WebSockets" (esa es la sospecha fácil y casi siempre equivocada).

Complemento: `setUser` debe ser **no-op si el payload es igual** (comparar campos
que la UI consume). Un `/auth/me` que devuelve un objeto nuevo en cada poll/foco
re-renderiza todo el shell sin cambio real de datos.

---

## 7. Bundle y carga

- **Fuentes variables**, no N pesos estáticos (declarar 9 pesos genera 9-18 woff2;
  una variable es 1 archivo). Acelera el FCP.
- **Code-splitting / import dinámico** de lo pesado (editores, librerías de
  charts, SDKs) — fuera del chunk inicial.
- **i18n lazy por locale** — no metas 5 idiomas en el bundle de todas las rutas si
  solo se usan 1-2. Retira idiomas sin revisar del bundle.
- `optimizePackageImports` para librerías grandes (iconos, charts).

---

## 8. Estado global (Zustand/Redux)

- **Selectores atómicos**: `useStore(s => s.user)`, no `const { user } = useStore()`
  (destructuring del store completo → re-render ante cualquier cambio del store,
  incluso de campos no relacionados).
- Nunca un selector que devuelva un objeto/array nuevo (rompe la igualdad
  referencial → re-render infinito o innecesario).
- El token JWT NO se persiste en el store (excluir vía `partialize`) — coherente
  con no usar `localStorage` para tokens.

---

## 9. Listas y virtualización

- Listas largas virtualizadas (`react-virtual`/`react-window`) con overscan
  pequeño.
- Filas memoizadas (`memo`) con callbacks estables (`useCallback`) cuando **no**
  esté activo **React Compiler 1.0** (con el compilador habilitado, la memoización
  es automática en build-time; deja `memo`/`useCallback` solo como *escape hatch*
  puntual).
- Paginación en servidor para colecciones grandes; no traer todo al cliente.

---

## 10. PWA

- **Service Worker sin cachear chunks/HTML de la app**: cachear el HTML te deja
  sirviendo un documento viejo que apunta a chunks que ya no existen tras un
  deploy. Cachea SOLO un shell offline (una página autocontenida) y sírvelo solo
  cuando una **navegación** falla por falta de red (network-first, no interceptes
  chunks/API).
- **Iconos**: 192 y 512 cuadrados (purpose `any`) + maskable; apple-touch-icon 180
  real; badge de push monocromo pequeño (no el icono a color grande, que Android
  muestra como mancha).
- **Install prompt**: captura `beforeinstallprompt` + botón "Instalar app"
  (oculto si ya instalada / en iOS).
- Manifest: `orientation: any` (no bloquear apaisado en tablets); `start_url`,
  `scope`, `display: standalone`.
- Web Push: VAPID, `applicationServerKey`, suscribir/desuscribir en el backend,
  handlers `push`/`notificationclick` en el SW.

---

## 11. Agrega en el servidor, no en el navegador

El defecto más caro que vas a encontrar en un panel de analítica **no se ve como
lentitud de render**: la pantalla pide las tablas ENTERAS y reduce en el cliente.

Medido sobre un conjunto de ~28 000 filas: la pantalla bajaba **~13,6 MB** por
carga para dibujar 3 KPIs, 12 puntos de una serie y 3 tortas. Y lo repetía en cada
cambio de rango. Tras mover la agregación a una función SQL que devuelve un árbol
JSON: **~2,1 KB**. Del orden de tres órdenes de magnitud.

**La base no era el cuello**: `EXPLAIN ANALYZE` de esa misma consulta daba 31 ms.
Todo lo demás era red y masticado en el hilo principal. Por eso este defecto
sobrevive a cualquier índice — y por eso "optimizar la query" no lo toca.

**Y no es sólo velocidad, es exposición.** El conjunto de datos entero viaja al
navegador y queda legible con las herramientas del desarrollador (o en el payload
del RSC) aunque la pantalla sólo dibuje totales. En datos de negocio sensibles eso
es una fuga silenciosa, sin ningún endpoint mal protegido.

### Cómo saber si lo tienes
Abre la pantalla, mira el tamaño de la respuesta de sus endpoints y compáralo con
lo que dibuja. Si bajas megabytes para pintar decenas de números, es esto.
Cualquier `.reduce(` / `.filter(` sobre la colección completa en una vista es la
huella.

### El matiz: el drill-down SÍ necesita filas
Al hacer clic en una porción se abre la tabla de ese corte, y ahí las filas hacen
falta — pero **sólo las de ese corte**, no las 20.000 por adelantado. El diseño
correcto son dos cosas, no una:

1. una función que devuelve los **agregados** de la pantalla, y
2. un endpoint **paginado** para el detalle que se abre.

No se elige entre las dos.

### Si usas CTEs, mira el hint de materialización
Un detalle que cambia el resultado por 2×: en PostgreSQL una CTE referenciada por
varios consumidores **se inlinea y se reevalúa una vez por consumidor**. Medido en
el mismo caso: **707 ms sin `MATERIALIZED` contra 331 ms con él** — y no por el
índice (usaba el mismo en los dos planes). Si tu snapshot calcula una base y luego
la agrupa de tres maneras, marca esa CTE.

---

## 12. Lo que llega del API se comprueba, no se supone

`(await res.json()) as T` es un **cast**: no verifica nada en tiempo de ejecución.
Mientras la respuesta tenga la forma esperada da igual — pero con un 200 de cuerpo
distinto (un endpoint que no existe en el backend desplegado, un intermediario que
contesta otra cosa) el campo llega `undefined`.

Si el componente que lo consume corre **en el servidor** y arranca con
`datos.reduce(...)`, eso no es una pantalla vacía: es una **excepción en el render
del servidor**, y el resultado es el error boundary sobre toda la ruta, sin decir
qué pasó. En producción el framework además omite el mensaje.

```tsx
// ✅ una comprobación barata convierte un crash mudo en un aviso legible
const filas = Array.isArray(resp?.filas) ? resp.filas : null;
const errores = [
  ...(resp?.errors ?? []),
  ...(filas === null ? ['El servicio devolvió un formato inesperado.'] : []),
];
return <Vista filas={filas ?? []} errores={errores.length ? errores : undefined} />;
```

Esto **no arregla la causa** — la hace visible. Que es justamente lo que falta
cuando alguien reporta "no se puede mostrar esta sección" y no hay nada más.

Corolario de despliegue: web y API que se despliegan por separado **se
desincronizan**. Una pantalla nueva que llama a un endpoint nuevo, con el backend
todavía en la versión anterior, es exactamente este caso. Vale la pena que la
respuesta desconocida degrade con aviso en vez de tumbar la ruta.

---

## 13. Medir animación: por lotes, no por operación

`performance.now()` está **engrosado a propósito** en los navegadores (del orden de
100 µs) como mitigación de canales laterales. Cronometrar una operación de
microsegundos con él mide el ruido del reloj, no la operación.

Mide **por lotes**: 60 a 20.000 iteraciones, con calentamiento del JIT, y divide.
Tres corridas para ver dispersión. Y reporta el rango, no un número — un valor
solo esconde la varianza.

Referencia real de una pieza decorativa bien construida, en Chrome headless sobre
una pantalla sintética:

| Qué | Medido |
|---|---|
| Elegir posición (lee el DOM + geometría) | 1,6 – 3,0 ms por aparición |
| Un cuadro del bucle (aritmética + escribir `transform`) | 2,1 – 3,9 µs |
| Total en el hilo principal | **0,011 – 0,017 % por minuto** |

Los `@keyframes` que animan sólo `transform`/`opacity` **no aparecen en la cuenta**
porque no cuestan JS: los compone la GPU. Si tu medición los incluye, estás
midiendo mal.

El invariante que hace que ese número sea posible es el de §2: cero `setState` en
el bucle, escrituras por `ref`, y **el bucle se apaga solo** al asentarse. Cómo
comprobar lo último de verdad: sustituye `requestAnimationFrame` por un lazo que
corra mientras el bucle pida cuadro — que el programa TERMINE y devuelva un número
finito es la prueba de que se detiene.

---

## 14. Estrategias de render: la decisión que más mueve la aguja

Dónde se construye el HTML determina el techo de rendimiento de toda la
aplicación. No hay una respuesta buena para todo; hay una respuesta por tipo de
pantalla.

| Estrategia | Dónde ocurre | Bueno para | El coste |
|---|---|---|---|
| **CSR** (cliente) | Navegador, tras descargar JS | Aplicaciones tras login, muy interactivas | Pantalla en blanco hasta que el JS carga y pide datos |
| **SSR** | Servidor, por petición | Contenido personalizado y fresco | El servidor trabaja en cada visita; TTFB depende de tus datos |
| **SSG** | En el build | Contenido que cambia poco | Hay que reconstruir para cambiar algo |
| **ISR / revalidación** | Build + refresco en segundo plano | Catálogos, blogs, listados semi-estáticos | Ventana de datos viejos, que hay que aceptar explícitamente |
| **Componentes de servidor (RSC)** | Servidor, sin enviar su JS | Reducir el bundle y acercar los datos | Modelo mental nuevo; frontera cliente/servidor sutil |
| **Streaming** | Servidor, por trozos | Pantallas con una parte lenta | Requiere diseñar los límites de suspensión |
| **Islas** | Estático + JS sólo donde hace falta | Sitios de contenido con algo interactivo | Menos adecuado para aplicaciones con mucho estado |
| **Edge** | Punto de presencia cercano | Personalización ligera, redirecciones, A/B | Sin acceso a tu base ni a tus servicios |

### Cómo elegir, en tres preguntas
1. **¿El contenido es igual para todos?** → estático o cacheado en el borde. Es la
   única O(1) que no toca tu infraestructura.
2. **¿Es personalizado pero se puede calcular en el servidor?** → SSR/RSC, y
   **streaming** si una parte tarda: manda la cabecera y el esqueleto de
   inmediato, y el trozo lento cuando llegue.
3. **¿Sólo importa tras interactuar?** → cárgalo bajo demanda, no en la primera
   pintura.

### Lo que casi siempre está mal
- **Renderizar en el servidor y volver a pedir lo mismo en el cliente al montar.**
  El servidor ya tenía los datos: pásalos como props. Si no, pagas dos veces y
  la pantalla parpadea.
- **Una cascada de servidor.** Un componente de servidor que espera datos, y
  dentro otro que espera más: las esperas se suman en vez de solaparse. Dispara en
  paralelo lo que no dependa entre sí.
- **Streaming sin límites de suspensión** — no hace nada: el trozo lento sigue
  bloqueando toda la respuesta.
- **Poner en el borde algo que necesita tu base**: cada consulta cruza el planeta
  entero y sale peor que en tu región.

### Next.js 16 (caching explícito y build)
- **`'use cache'` / Cache Components (`cacheComponents: true`):** el caching pasa a
  ser explícito y *opt-in* por archivo, componente o función async (PPR: shell estático
  + streaming dinámico con `<Suspense>`). No asumas caching implícito de Next 14 ni
  apliques `'use cache'` dentro de `proxy.ts` (que reemplaza a `middleware.ts` en
  runtime Node.js).
- **Turbopack** es el bundler estable y por defecto en `next dev` y `next build`.

---

## 15. Las tres métricas que miden la experiencia, y qué mueve cada una

| Métrica | Qué mide | Qué la arregla de verdad |
|---|---|---|
| **LCP** | Cuándo aparece el contenido principal | Que el HTML venga con el contenido; imagen del héroe priorizada y del tamaño justo; menos cascadas antes de la primera pintura |
| **INP** | Cuánto tarda la interfaz en responder a una interacción | Menos JavaScript en el hilo principal; trocear tareas largas; nada de trabajo pesado en el manejador del evento |
| **CLS** | Cuánto salta el contenido al cargar | Reservar el espacio: dimensiones en imágenes, esqueletos con la forma real, nada que se inyecte por encima |

Tres cosas que conviene tener claras:

- **Se miden con usuarios reales, no en tu portátil.** Tu máquina y tu red son el
  percentil 1. Mide en campo o al menos con limitación de CPU y red.
- **INP sustituyó a la métrica de primer retraso** justamente porque medir sólo la
  primera interacción escondía las aplicaciones que se degradan al usarlas.
- **Fija un presupuesto y hazlo fallar el pipeline.** «Menos de X KB de JS en la
  ruta principal» sólo se cumple si algo lo comprueba automáticamente.

---

## 16. Hidratación: el impuesto invisible del render en servidor

El servidor manda HTML; después el navegador descarga el JS y **vuelve a
construir el árbol** para atarle los eventos. Durante ese rato la pantalla **se
ve pero no responde** — el peor estado posible, porque parece lista.

- **Menos JavaScript enviado = menos hidratación.** Un componente que no necesita
  interactividad no debería mandar su código al navegador.
- **Hidratación selectiva / diferida** para lo que está fuera de la vista o detrás
  de una interacción.
- **La causa nº 1 de errores de hidratación** es renderizar algo distinto en
  servidor y en cliente: fechas con la zona local, valores aleatorios, `window`.
  Todo eso va después del montaje, no durante.

---

## 17. La red antes del render: cascadas y prioridades

Muchas pantallas lentas no ejecutan nada lento: **esperan en fila**.

- **Busca la cascada** en la línea de tiempo: HTML → JS → petición de datos →
  segunda petición que depende de la primera. Cada escalón suma un viaje completo.
- **Lo que no depende, va en paralelo.** Y lo que se sabe de antemano, se
  **precarga**: `preconnect` al origen de datos, `preload` de la fuente y de la
  imagen principal.
- **Prioriza explícitamente.** `fetchpriority="high"` en la imagen principal,
  `loading="lazy"` en lo que está abajo, `defer` en los scripts que no pintan.
- **Los scripts de terceros son el sospechoso habitual**: analítica, chat,
  etiquetas. Cárgalos después de la primera pintura, y mide cuánto cuestan de
  verdad antes de defenderlos.

---

## 18. Imágenes, fuentes y activos

Suelen ser la mayoría de los bytes, y casi siempre son la victoria más fácil:

- **Formatos modernos** (AVIF/WebP), **dimensiones correctas** por punto de corte
  (`srcset`), y **nunca** una imagen de 3000 px escalada por CSS a 300.
- **`width` y `height` siempre**, para que el hueco esté reservado (CLS).
- **Fuentes**: subconjunto de caracteres, `font-display: swap`, precarga de la que
  se ve primero, y una pila de respaldo métricamente parecida para que no salte el
  texto.
- **Iconos como SVG en línea o sprite**, no una fuente de iconos entera.
- **Todo lo estático con caché inmutable y nombre con hash**: se sirve del borde
  para siempre y se invalida cambiando el nombre.

---

## 19. Re-renders: memoizar lo que hay que memoizar

- **Primero mide con el perfilador del framework** qué se re-renderiza y por qué.
  Memoizar a ciegas añade coste de comparación sin beneficio.
- **La causa nº 1** es pasar objetos, arrays o funciones creados en el render como
  props: son nuevos en cada pasada, así que nada memoizado sirve.
- **Contexto: divídelo.** Un único contexto con todo hace re-renderizar a todos
  los consumidores cuando cambia cualquier cosa. Un contexto por preocupación, o
  un selector que sólo se suscriba a la porción que usa.
- **Sube el estado sólo lo necesario, y bájalo cuando puedas.** Estado de alta
  frecuencia (arrastre, scroll, input) aislado en el componente más pequeño
  posible — o fuera de React, por referencia.

---

## 20. Trabajo pesado fuera del hilo principal

Si algo tarda más de ~50 ms, bloquea la interacción:

- **Trocea las tareas largas** cediendo el hilo entre trozos.
- **Web Worker** para lo que de verdad es cómputo: parsear un archivo grande,
  procesar imágenes, cifrar, comprimir. La regla práctica: si el usuario puede
  notarlo, no va en el hilo principal.
- **Y antes de nada, pregúntate si ese trabajo debería estar en el navegador.**
  Parsear un Excel de 50 000 filas en el cliente es una decisión; hacerlo en el
  servidor suele ser mejor decisión.

---

## 21. Checklist de la capa de frontend

- [ ] La estrategia de render de cada pantalla es una decisión, no la que traía la
      plantilla.
- [ ] El HTML de la primera pintura ya trae el contenido principal.
- [ ] No se vuelve a pedir en el cliente lo que el servidor ya tenía.
- [ ] No hay cascadas de peticiones que puedan ir en paralelo.
- [ ] Hay presupuesto de bundle, y algo lo comprueba automáticamente.
- [ ] Ninguna animación pasa por el estado del framework.
- [ ] Las listas largas están virtualizadas.
- [ ] Las imágenes llevan dimensiones, formato moderno y tamaño por punto de corte.
- [ ] Nada pesado corre en el hilo principal.
- [ ] Se midió con CPU y red limitadas, no sólo en la máquina de desarrollo.
