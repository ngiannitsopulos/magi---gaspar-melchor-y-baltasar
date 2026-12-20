# Referencia — Praxis del frontend

El frontend pinta y pide. Cuanto más claro sea eso en la estructura, menos
posibilidades hay de que un día decida algo.

---

## 1. La escalera atómica

```
atoms       primitivos de un solo propósito — un input, un botón, un icono
molecules   composiciones de átomos — campo de contraseña, paginación, tarjeta
organisms   composiciones con forma de funcionalidad — la vista de un módulo
templates   el chrome de la página — shell de la app, shell de autenticación
```

Cuatro reglas:

1. **Una responsabilidad por archivo.** Si estás añadiendo una segunda, divide.
2. **Un átomo no sabe nada de ningún módulo.** Si menciona un tipo de negocio, no
   es un átomo: promuévelo a molécula u organismo. La prueba: ¿serviría igual en
   otra aplicación?
3. **Eleva antes de duplicar.** La segunda vez que un patrón aparece, se extrae.
4. **Añade una ranura, no una copia.** Cuando un componente reutilizable necesita
   algo específico en un sitio, se le añade un hueco genérico
   (`action?: ReactNode`), no una subclase para ese caso. La forma se reutiliza; el
   contenido específico vive en quien lo consume.

**Un organismo no importa el organismo de otro módulo.** Lo compartido baja a
átomo/molécula o a un helper común. Un módulo que alcanza el interior de otro es
un módulo que ya no se puede mover.

---

## 2. La frontera servidor/cliente

En un framework con servidor, el archivo que lee cookies y el que se manda al
navegador viven en la misma carpeta. **Declara la frontera y que el build la haga
cumplir:**

```ts
import "server-only";   // el build FALLA si esto acaba en el bundle
```

**El patrón de división:** cuando un archivo de datos necesita la sesión, se marca
como de servidor y los **tipos y helpers puros se mueven a un archivo hermano** que
el cliente sí puede importar. Los errores raros de compilación casi siempre son
una división que faltó.

> **Nota Next.js 16:** `proxy.ts` (ejecutado en runtime **Node.js**) reemplaza a
> `middleware.ts` para delimitar la frontera de red/BFF. Además, el caching es
> explícito y *opt-in* mediante `'use cache'` / Cache Components (`cacheComponents: true`)
> — no aplica dentro de `proxy.ts`.

---

## 3. Datos: quién los tiene y quién los refresca

**Los datos que participan en operaciones de escritura no se cachean.**

```ts
// ✅ la vista lee de props resueltas en servidor
fetch(url, { cache: "no-store" })
// y tras mutar, se vuelve a resolver
router.refresh()
```

Una caché aquí produce el síntoma más frustrante que hay: **«tengo que salir y
volver para ver mi edición»**.

**Y no copies el estado del servidor a estado local:**

```tsx
// ❌ dos verdades: la de arriba cambia y ésta no se entera
const [items, setItems] = useState(initialItems);
// ✅ una sola: la que baja como prop
function Vista({ items }: { items: Item[] }) { ... }
```

El estado local es para lo que **sólo importa dentro del navegador**: qué pestaña
está abierta, qué filtro está puesto, si un panel está desplegado.

---

## 4. Todo estado es una pantalla

Cada vista tiene cuatro, y las cuatro se diseñan:

| Estado | Qué muestra |
|---|---|
| **Cargando** | Una forma parecida al contenido, no un spinner centrado |
| **Vacío** | Por qué está vacío y qué hacer — no una tabla con cero filas |
| **Error** | Qué pasó y qué puede hacer el usuario. Con el identificador de correlación |
| **Sin permiso** | Que no es un error de la aplicación |

**Un error nunca se traga.** Si la llamada devuelve errores parciales, la pantalla
los muestra; si el dato no se pudo obtener, lo dice. En una plataforma que maneja
dinero, **el hueco se declara** — no se rellena con un cero.

---

## 5. Formularios

- **Validación en el cliente para la UX, en el servidor para el control.** La del
  cliente es cortesía; la única que cuenta es la del servidor.
- **Un botón que envía se deshabilita mientras viaja** — y el estado de envío se
  ve, para que nadie pulse dos veces.
- **Los errores se muestran junto al campo**, no en un banner que obliga a
  adivinar cuál falló.
- **Nada de secretos en el cuerpo de la respuesta** para que el cliente los pinte.

---

## 6. Listas: paginación y filtros

Un helper único (`usePagination(items)`) que devuelve la página, el tamaño y el
recorte, y que **se ajusta solo cuando la lista se encoge** por debajo de la
página actual.

Y la regla que se olvida: **todo filtro vuelve a la página 1.** Sin eso, filtrar
deja al usuario en una página vacía y parece que no hay resultados.

---

## 7. Importar y exportar

- **La importación se parsea en el cliente y se envía en lote**, con un contrato
  de error por fila: `{ insertados, errores[] }`. Que la pantalla muestre las dos
  mitades — «entraron 40, fallaron 3 y por qué» — es infinitamente mejor que un
  todo-o-nada.
- **La exportación toma el conjunto filtrado que se está viendo**, no todo. Lo que
  se exporta debe coincidir con lo que se ve.

---

## 8. El chrome de la aplicación

Un solo componente envuelve todas las rutas y decide qué lleva chrome y qué no
(pantallas de autenticación, informes imprimibles, páginas legales). **Una lista
explícita de prefijos sin chrome**, no una cadena de condiciones repartida.

Y el usuario se resuelve **en el servidor**, una vez, y baja como prop. No una
llamada por componente que lo necesite.

---

## 9. Movimiento y percepción

Esto pertenece a la piel de la aplicación, pero tiene una regla estructural:

**Un reloj no sincroniza con una transición.** Desmontar un elemento con
`setTimeout` mientras el CSS lo está animando produce un corte visible, porque son
dos relojes distintos. Escucha el final real de la transición y usa el temporizador
sólo como red de seguridad:

```ts
nodo.addEventListener("transitionend", (e) => {
  if (e.propertyName !== "opacity" || e.target !== nodo) return;
  desmontar();
});
```

Y **respeta `prefers-reduced-motion`**: para quien lo pide, el cambio ocurre sin
recorrido, no más despacio.

---

## 10. Accesibilidad, como parte del trabajo y no como repaso

- **Objetivos táctiles de 44pt mínimo.**
- **Contraste suficiente**, y un modo que responda a `prefers-contrast`.
- **Foco visible** y orden de tabulación coherente.
- **Lo decorativo se oculta a los lectores de pantalla**; lo que informa tiene
  texto.
- **El color nunca es el único portador de significado.**

---

## 11. Copia

- **Al usuario se le dice qué pasó y qué puede hacer**, en su idioma y sin
  vocabulario interno.
- **La interfaz no explica cómo funciona por dentro.** Un texto que menciona la
  tabla, el proceso de sincronización o el nombre de una variable es una fuga de
  implementación y envejece mal.
- **Los identificadores del código y los mensajes de commit van en inglés**; la
  copia visible, en el idioma del producto. Los comentarios explican **por qué**,
  no qué.

---

## 12. Estado: cuatro clases, cuatro herramientas

Meterlo todo en un mismo almacén global es la causa nº 1 de frontends imposibles
de mantener. Son cuatro cosas distintas:

| Clase | Qué es | Dónde vive |
|---|---|---|
| **De servidor** | Datos que son de la base y están de visita | Resueltos en servidor y bajados como props, o una capa de datos con revalidación. **Nunca copiados a estado local** |
| **De interfaz** | Pestaña abierta, panel desplegado, fila seleccionada | En el componente. Sube sólo hasta el ancestro común que lo necesita |
| **De URL** | Filtros, página, búsqueda, qué recurso se mira | **En la URL.** Es lo que hace que compartir un enlace funcione y que atrás/adelante hagan lo esperado |
| **De sesión de cliente** | Tema, idioma, preferencias | Contexto + almacenamiento local, con valor por defecto si falla la lectura |

**El error más caro es tratar el estado de servidor como si fuera propio.** En
cuanto lo copias a un `useState`, tienes dos verdades y una de ellas envejece.

**Y el más frecuente es no usar la URL.** Un filtro que no está en la URL no se
puede compartir, no sobrevive a recargar y rompe el botón atrás — tres quejas
distintas con la misma causa.

---

## 13. Formularios

- **Un modelo de datos, no veinte estados sueltos.** Un solo objeto y un esquema de
  validación compartido con el servidor cuando el lenguaje lo permita.
- **Valida en el momento correcto**: al salir del campo la primera vez, al escribir
  sólo después de haber fallado. Validar en cada tecla desde el principio grita al
  usuario mientras escribe.
- **El error va junto al campo** y describe **cómo arreglarlo**, no qué regla se
  violó.
- **El botón se deshabilita mientras envía y lo dice**; y la operación es
  idempotente por si se pulsa dos veces igualmente.
- **No pierdas lo escrito.** Si el envío falla, el formulario conserva los datos.
  Si el formulario es largo, guarda el borrador.
- **Y el servidor valida lo mismo, siempre.** Lo del cliente es cortesía.

---

## 14. Navegación y URL

- **La URL describe el estado de la pantalla.** Si dos personas ven cosas distintas
  con la misma URL, algo que debería estar ahí no está.
- **Atrás y adelante funcionan**, incluidos los modales que merecen ser una ruta
  (uno que representa un recurso lo merece; uno de confirmación, no).
- **Enlaces reales para navegar** (`<a>`/`<Link>`), no `onClick` con navegación
  programática: rompe abrir en pestaña nueva, copiar el enlace y la accesibilidad.
- **Estados de carga por segmento**, para que navegar no congele la pantalla
  anterior.
- **Y guarda la posición del scroll** al volver a una lista larga.

---

## 15. Sistema de diseño: decisiones, no adornos

- **Tokens, no valores sueltos.** Color, espaciado, radio, sombra, duración y
  curva de animación viven en variables. Un hex a mano en un componente es el
  primer paso hacia una interfaz que no se parece a sí misma.
- **Escalas cerradas.** Espaciados de una escala (4/8/12/16/24…), no números
  arbitrarios. Limita las opciones y desaparecen las discusiones.
- **Un componente por decisión visual.** Si hay tres maneras de dibujar un botón
  primario, ninguna es la buena.
- **Los estados forman parte del componente**: reposo, hover, foco, activo,
  deshabilitado, cargando, error. Un componente sin estado de carga obliga a
  inventarlo en cada uso.
- **Tema claro y oscuro desde el principio** si va a haberlos: retrofitarlos
  obliga a revisar cada color.

---

## 16. Internacionalización y formato

Aunque hoy haya un solo idioma, dos decisiones cuestan poco ahora y mucho después:

- **Ningún texto literal dentro de un componente.** Aunque no traduzcas, tener los
  textos en un sitio ya paga solo cuando hay que cambiar la terminología.
- **Formatea con las APIs de internacionalización**, no a mano: fechas, números,
  monedas, plurales y listas cambian por región y equivocarse es fácil.
- **La zona horaria es la del usuario** y las fechas se muestran en su zona
  (`dominio-y-consistencia.md` §6).
- **No concatenes frases.** «Has borrado » + n + « elementos» no se traduce a un
  idioma con plurales distintos ni con otro orden de palabras.

---

## 17. Cuando algo falla en el cliente

- **Límites de error por región**, para que un componente roto no deje la
  aplicación en blanco. Con un mensaje útil y una forma de recuperarse.
- **Los errores del cliente se reportan** con contexto (ruta, versión,
  identificador de correlación). Sin eso, «a veces falla» es lo único que sabrás.
- **Distingue el fallo transitorio del definitivo**: red caída y sesión inválida no
  se tratan igual, y confundirlos expulsa a los usuarios en cada despliegue.
- **Y nunca dejes un estado de carga infinito.** Todo lo que espera tiene tiempo
  máximo y un camino de salida.

---

## 18. Accesibilidad: lo que hay que hacer y no es negociable

- **HTML semántico primero.** Un `<button>` trae foco, teclado y semántica gratis;
  un `<div onClick>` no trae nada y hay que reconstruirlo entero.
- **Todo lo que se hace con ratón se hace con teclado**, en un orden que tenga
  sentido, con el foco visible.
- **Modales**: atrapan el foco, se cierran con Escape y devuelven el foco a donde
  estaba.
- **Etiquetas asociadas** a cada campo, y los errores anunciados.
- **Contraste suficiente**, objetivos de 44 px, y **el color nunca es el único
  portador de significado**.
- **Respeta `prefers-reduced-motion`**: para quien lo pide, el cambio ocurre sin
  recorrido.
- **Comprueba con el teclado y con un lector de pantalla.** Cinco minutos
  encuentran más que cualquier auditoría automática.
