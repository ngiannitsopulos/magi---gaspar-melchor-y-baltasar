# Referencia — Percepción, espera y movimiento

**La velocidad percibida es optimización real**, y muchas veces la más barata: no
requiere tocar la base ni el backend.

La lección central: **una app se siente lenta o "muerta" por FALTA DE RESPUESTA
INMEDIATA, no por los milisegundos reales.** El usuario no cronometra; percibe.
Un click que no acusa recibo en el mismo frame se siente roto aunque el resultado
llegue en 800ms. El objetivo de esta dimensión: que CADA interacción responda al
instante y que el movimiento comunique qué está pasando — que la app se sienta
viva, no que "tenga animaciones".

**Regla de oro: primero el feedback, luego el trabajo.** El orden correcto es
(1) acusar el click en <100ms, (2) hacer el trabajo, (3) reconciliar. Casi todos
los "se siente lento" son en realidad "no me respondió cuando lo toqué".

---

## 1. El botón muerto — el bug de UX #1

Síntoma típico: *"presiono un botón y no hace nada; a veces creo que no lo
presioné y 1-2s después recién carga la otra pantalla."* Eso NO es un problema de
velocidad de carga — es **ausencia de acuse de recibo**. El trabajo tarda 1-2s
(normal), pero durante ese tiempo la UI no cambió nada, así que el usuario no
sabe si su click registró.

El fix NO es (solo) "hacer la carga más rápida". Es: **el control cambia de estado
en el mismo frame del click**, antes de que empiece el trabajo.

```tsx
// ❌ El click dispara trabajo async y la UI no cambia hasta que termina
<button onClick={() => router.push('/panel')}>Ir al panel</button>

// ✅ Acuse inmediato: estado pending + disabled/spinner EN EL CLICK
const [navigating, setNavigating] = useState(false);
<button
  disabled={navigating}
  onClick={() => { setNavigating(true); router.push('/panel'); }}
>
  {navigating ? <Spinner/> : 'Ir al panel'}
</button>
```

Checklist del acuse (todo control interactivo lo cumple):
- **Estado visual inmediato**: `:active` (scale/opacity), `disabled`+spinner, o
  cambio optimista — en el mismo frame, sin esperar la red.
- **Anti doble-submit**: el control se deshabilita mientras hay trabajo en vuelo.
- **Cursor**: `pointer` en lo clickeable; `not-allowed`/`progress` si está
  deshabilitado/ocupado.

Este es el anti-patrón estrella a cazar en un pase de hardening: **un control sin
estado `pending`.** Arréglalo primero — es el que más mejora la percepción con el
menor diff.

## 2. Los umbrales de percepción (por qué 100ms/1s importan)

Diseña contra estos umbrales (HCI clásico, siguen vigentes):
- **≤100ms** → se siente **instantáneo**. El acuse de un click DEBE caer aquí.
  Hover, focus, tap: siempre.
- **≤1s** → el usuario mantiene el hilo, pero **necesita feedback** (spinner/
  skeleton) si pasa de ~300ms.
- **>1s** → mostrar **progreso** (skeleton con forma, barra). Empieza a dudar.
- **>10s** → barra determinada + poder **cancelar** + mensaje de qué pasa.

Consecuencia práctica: no persigas bajar 800ms→400ms si durante esos ms la UI está
congelada. Primero pon el acuse en <100ms; el 800ms real se vuelve tolerable.

## 3. Optimistic UI — aplica el cambio antes de la confirmación

Para acciones de baja probabilidad de fallo (enviar mensaje, like, toggle, mover
card, marcar leído): **refleja el cambio en la UI de inmediato**, dispara la
mutación en segundo plano, y **revierte con aviso si falla**. Es el emit-first del
backend, del lado del cliente.

```tsx
useMutation({
  mutationFn: toggleFavorito,
  onMutate: async (id) => {
    await qc.cancelQueries({ queryKey: ['item', id] });
    const prev = qc.getQueryData(['item', id]);
    qc.setQueryData(['item', id], i => ({ ...i, favorito: !i.favorito })); // instantáneo
    return { prev };
  },
  onError: (_e, id, ctx) => {
    qc.setQueryData(['item', id], ctx.prev);   // rollback
    toast.error('No se pudo actualizar — reintenta.');
  },
  onSettled: (_d, _e, id) => qc.invalidateQueries({ queryKey: ['item', id] }), // reconcilia
});
```
Reglas: guarda el estado previo para el rollback; reconcilia con la respuesta real
(`onSettled`); el error debe ser **visible** (toast/inline), nunca silencioso — si
revertiste algo, el usuario tiene que enterarse.

## 4. Toda interacción es una máquina de estados: idle → pending → success/error

El estado que casi siempre falta es **pending** (es el botón muerto de la §1).

```tsx
<button disabled={isPending} aria-busy={isPending}>
  {isPending ? 'Guardando…' : 'Guardar'}
</button>
```
- **pending**: deshabilita, spinner inline, texto que cambia ("Guardando…").
- **success**: confirma (toast breve, check, o el dato ya actualizado en pantalla).
- **error**: mensaje accionable (qué pasó + reintentar), no un toast genérico.

## 5. Navegación instantánea — prefetch por intención

"Cargar contenido al pasar el ratón o al entrar de una vez": precargar **antes**
del click. Al hacer hover/focus sobre un link o card, el usuario declara intención
~200-300ms antes de hacer click — usa esa ventana para precargar la ruta Y sus
datos. Cuando hace click, ya está.

```tsx
<Link
  href={`/items/${id}`}
  prefetch                                  // Next precarga el bundle de la ruta
  onMouseEnter={() => qc.prefetchQuery({ queryKey: ['item', id], queryFn: () => getItem(id) })}
  onFocus={()      => qc.prefetchQuery({ queryKey: ['item', id], queryFn: () => getItem(id) })}
/>
```
Estrategias, de más barata a más agresiva:
- **On hover/focus** (intención): el mejor costo/beneficio. Precarga solo lo que el
  usuario está a punto de tocar.
- **On viewport** (`IntersectionObserver`): precarga lo que entra en pantalla
  (la ruta más probable de una lista).
- **Eager on mount** ("de una vez"): solo para 1-2 destinos de altísima
  probabilidad y **con presupuesto** — un burst de prefetch al montar satura pool
  + RTT y es contraproducente (ver `capa-frontend.md` §5). No precargues "todo
  por si acaso".
- **Snapshot optimista**: si ya tienes el dato en la lista, siembra el detalle con
  él mientras llega el fresh → la pantalla aparece poblada al instante y reconcilia.

## 6. Skeletons con forma > spinners genéricos

Un spinner centrado dice "espera" pero no reduce la percepción ni evita el salto de
layout. Un **skeleton con la forma del contenido real** (mismas alturas/columnas)
comunica qué va a aparecer y **elimina el CLS** al llegar los datos.
- Skeleton para **cargar una vista/lista/tarjeta**; debe calcar el layout final.
- Spinner solo para **una acción puntual** dentro de un control (botón, "cargar más").
- En App Router: `loading.tsx` por ruta renderiza el skeleton durante la carga del
  segmento (sin él, la pantalla anterior se **congela** — `capa-frontend.md` §3).
- Nunca una pantalla en blanco: siempre skeleton/placeholder.

## 7. Transiciones de entrada/salida y continuidad de layout

Que las cosas **aparezcan y desaparezcan**, no que parpadeen:
- **Enter/exit** de modales, drawers, toasts, popovers, filas: `opacity` +
  `translate`/`scale` pequeño. Entrada `ease-out` (rápido→lento, responsivo),
  salida `ease-in`, 150-250ms.
- **Desmontaje animado**: sin `AnimatePresence` (o equivalente) los elementos
  desaparecen de golpe. Anima la salida antes de desmontar.
- **Continuidad (FLIP / shared element)**: cuando un elemento cambia de posición/
  tamaño (abrir una card a detalle, reordenar), que **viaje** en vez de saltar.
  FLIP (First-Last-Invert-Play) anima layout con transforms a 60fps.
- **Stagger** en listas: al aparecer N items, escalona 30-50ms entre cada uno →
  cascada, no bloque. Comunica orden y se siente vivo.

## 8. Hovers y micro-interacciones suaves

Lo que hace que una app se sienta "pulida":
- **Transiciones explícitas, nunca `transition: all`**: lista las props
  (`transition: background-color 150ms ease-out, transform 150ms ease-out`).
  `all` repinta propiedades que no cambian y puede tocar layout.
- **Feedback en cada elemento clickeable**: hover (color/elevación sutil) +
  `:active` (`scale(0.98)`) = sensación táctil. 120-200ms.
- **`:focus-visible`** con outline claro: accesibilidad + teclado. Nunca
  `outline: none` sin reemplazo.
- **Anima solo `transform` y `opacity`** (las únicas que el compositor resuelve sin
  layout/paint). Animar `width/height/top/left/margin/box-shadow/filter` en hover o
  en loops causa jank. Para sombras: cruza opacidad entre dos sombras precomputadas.

## 9. Movimiento con propósito (no decorativo) — evita el "AI-slop motion"

Cada animación debe **comunicar**: de dónde salió un elemento, la causa-efecto, la
jerarquía. Si no ayuda a entender, sobra.
- **Duraciones**: micro-interacción 100-200ms, transición media 200-350ms,
  movimiento grande/espacial 350-500ms. Más de ~500ms se siente lento.
- **Easing**: `ease-out` para entradas (responsivo), `ease-in` para salidas,
  `ease-in-out`/spring para movimiento continuo o físico (arrastre, sheets).
- **Consistencia por tokens**: define `--dur-fast/--dur-med`, `--ease-out/
  --ease-standard` y úsalos en TODA la app. Duraciones/eases ad-hoc se sienten
  amateur.
- Anti-slop: nada de rebotes gratuitos, nada que se mueva "porque sí", nada de
  páginas que animan todo a la vez al cargar. El movimiento sirve a la tarea.

## 10. `prefers-reduced-motion` (regla dual)

- **Webs públicas y proyectos de terceros / WCAG (obligatorio):** respeta SIEMPRE
  la preferencia del sistema con una versión más suave (reduce/elimina traslados y
  escalas grandes; mantén opacidad/cambios sutiles). Es accesibilidad y evita mareo
  vestibular.
- **Plataformas internas propias de Nicoladis (`plataforma-interna`):** prevalece
  la decisión explícita del dueño de **animar siempre sin rama reducida**.
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: .01ms !important;
    transition-duration: .01ms !important;
  }
}
```
En JS: `matchMedia('(prefers-reduced-motion: reduce)')` para saltarte animaciones
costosas.

## 11. 60fps y jank (fluido o estorba)

- **Solo `transform` y `opacity`** en lo que anima por frame (ver
  `capa-frontend.md` §2: rAF por ref, no `setState` por frame).
- **`will-change`** con moderación y solo durante la animación (dejarlo puesto
  siempre consume memoria/capas).
- **`content-visibility: auto`** y virtualización para listas largas.
- Mide con Long Animation Frames / DevTools: si un hover o transición dispara
  "recalculate style / layout / paint" grande, estás animando la propiedad
  equivocada.

## 12. Búsqueda y entrada en vivo

- **Debounce** de inputs de búsqueda (250-350ms) + indicador "buscando…". Sin
  debounce, disparas una request por tecla.
- **Cancela requests obsoletos** (`AbortController`): si el usuario sigue tecleando,
  un resultado viejo no debe pisar al nuevo (race "último que responde gana").
  React Query lo maneja por queryKey.
- **Mantén foco y posición**: refrescar resultados no debe robar el foco del input
  ni saltar el scroll.

## 13. Estados vacíos y errores con vida

- **Empty state útil**: qué es esta vista, por qué está vacía, y un CTA para empezar
  ("Aún no tienes elementos — importa o crea el primero"). Nunca un "0 resultados"
  pelado.
- **Error accionable**: qué pasó (en humano) + botón de reintentar. Distingue error
  transitorio (reintentar) de error real.
- **Confirmaciones**: toast no bloqueante para éxito; inline junto al campo para
  validación; modal solo para acciones destructivas/irreversibles.

## 14. Accesibilidad = UX (no es un extra)

- **Foco visible** y orden de tabulación lógico; todo operable por teclado.
- **`aria-live`** para cambios dinámicos (que el lector anuncie "guardado", "3
  resultados nuevos"). Un cambio visual sin anuncio no existe para quien no ve.
- **Targets táctiles ≥44×44px**; contraste AA (4.5:1 texto normal).
- No dependas solo del color para comunicar estado (añade icono/texto).
- Modales: atrapan foco, cierran con `Esc`, devuelven el foco al disparador.

## 15. Percepción de velocidad extremo a extremo

Une esta dimensión con el backend:
- **Emit-first / optimista** para que el efecto se vea ya (la skill `melchor`, `backend-praxis.md`).
- **Cachea lo estable en cliente con criterio** (React Query `staleTime`) para que
  "volver atrás" sea instantáneo — pero **NO caches datos vivos** (un feed, un
  detalle en vivo): ahí la frescura es la feature (`capa-backend.md` §8).
- **Preserva estado al navegar** (scroll, filtros, pestaña activa) para que volver
  no sea empezar de cero.
- El resultado buscado: que la app se sienta **viva y predecible** — cada acción
  responde al instante, cada espera se explica, cada transición comunica. Eso es lo
  que el usuario llama "dinámica y viva".

---

Nota de alcance para el pase de hardening: esta dimensión se audita leyendo los
componentes reales (botones de acción, formularios, navegación entre rutas, listas).
El anti-patrón estrella a cazar es **el control sin estado `pending`** (el botón
muerto). Arréglalo primero: máximo impacto en la percepción, mínimo diff.
