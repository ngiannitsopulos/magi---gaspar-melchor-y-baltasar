# Referencia — Pruebas, entrega y evolución del código

Cómo se consigue que un sistema siga siendo modificable dentro de dos años, que es
la única definición de calidad que sobrevive al contacto con la realidad.

---

## 1. Qué se prueba: valor, no cobertura

**La cobertura es un mal objetivo.** Un 90 % logrado probando getters da confianza
falsa; un 40 % que cubre las reglas de negocio, los invariantes de seguridad y los
casos límite es infinitamente más útil.

Prueba, por este orden:

1. **Las decisiones de negocio con casos límite.** Cómo se agrupa un período, qué
   entra en un rango, cómo se reparte un redondeo, qué transiciones son válidas.
   **Es donde una regla tácita se vuelve explícita** — y a menudo escribir la
   prueba es lo que revela que la regla no estaba decidida.
2. **Los invariantes de seguridad.** Que B no lea lo de A; que un `PATCH` no
   escriba el rol. Un fix de seguridad sin prueba se vuelve a abrir.
3. **Lo que ya se rompió una vez.** Cada incidente deja una prueba. Es la regla
   con mejor retorno de todas.
4. **Los contratos**: dos archivos que deben coincidir, el esquema publicado
   contra lo que devuelve el servidor, los tipos del cliente contra los del
   servidor.
5. **Los caminos críticos de punta a punta**: registrarse, entrar, la operación
   que da dinero. Pocos, estables, y de verdad.

**No pruebes**: código trivial, detalles de implementación privados (cada
refactor los rompe sin que nada esté mal), ni bibliotecas de terceros.

---

## 2. La forma de la pirámide, y por qué importa

| Nivel | Cuántas | Qué dan | Qué cuestan |
|---|---|---|---|
| **Unitarias** | Muchas | Milisegundos, señal precisa | No prueban que las piezas encajen |
| **De integración** | Bastantes | Prueban la costura: base real, migraciones reales | Más lentas, necesitan entorno |
| **De extremo a extremo** | Pocas | Prueban que el producto funciona | Lentas, frágiles, caras de mantener |

**El nivel más rentable en aplicaciones de datos es el de integración**, con una
base de verdad (un contenedor efímero), porque ahí viven los errores reales: una
migración, una consulta, un `WHERE` de aislamiento, un `ON CONFLICT`. Simular la
base con dobles prueba tus suposiciones sobre la base, no la base.

**Las de extremo a extremo se vuelven una carga** si son muchas o inestables. Una
suite que falla de vez en cuando sin motivo se ignora, y entonces no protege nada.
**Una prueba inestable se arregla o se borra el mismo día.**

---

## 3. Pruebas que no mienten

- **Deterministas.** Nada de reloj real, aleatoriedad sin semilla, red, ni orden
  de ejecución. Congela el tiempo, siembra el azar, aísla la red.
- **Independientes.** Cada una crea lo que necesita y no depende de lo que dejó
  otra. Si el orden importa, hay estado compartido — y eso es el bug.
- **Con nombre que dice la regla**: `no_permite_cancelar_un_pedido_enviado` vale
  más que `test_cancelar_2`. Al fallar en el pipeline, el nombre **es** el
  diagnóstico.
- **Una razón para fallar.** Veinte aserciones en una prueba hacen que el fallo no
  diga nada.
- **Datos de prueba construidos con ayudantes** (`unPedido({estado:"enviado"})`),
  no con fixtures gigantes que nadie entiende ni se atreve a tocar.
- **Prueba el fallo, no sólo el éxito.** Qué pasa con la entrada inválida, sin
  permiso, con el tercero caído, con dos peticiones a la vez.
- **Y cuidado con simular de más**: un test donde todo está simulado sólo
  comprueba que escribiste las simulaciones que esperabas.

---

## 4. El pipeline: lo que tiene que fallar solo

Sin automatizar, ninguna regla de este documento sobrevive a un martes con prisa.

- **Formato y linter** — que no se discuta el estilo en las revisiones nunca más.
- **Tipos** (`tsc --noEmit` o equivalente).
- **Pruebas**, con las lentas separadas para no bloquear cada empujón.
- **Auditoría de dependencias.**
- **Comprobación del bundle** contra un presupuesto, si es una aplicación web.
- **Que las migraciones apliquen** sobre una base limpia **y** sobre una copia del
  esquema de producción.
- **Reglas propias del proyecto**: que ningún controlador acceda al repositorio
  directamente, que ninguna variable secreta lleve el prefijo público. Una regla de
  lint personalizada vale por cien menciones en una revisión.
- **Arquitectura viva**: si el repo mantiene `docs/architecture/*.c4`, valida en
  CI con `npx likec4 build` (complementado con `Graphify`: `GRAPH_REPORT.md` /
  `graph.json` en repos medianos/grandes).

**Rápido o se salta.** Si el pipeline tarda 40 minutos, la gente empuja sin
esperarlo. Los diez primeros minutos deben dar el 90 % de la señal.

### Tooling moderno de verificación y contratos (2025–2026)
- **TypeScript 6→7 (`tsgo`, compilador nativo Go):** ~9–13× más rápido en `tsc`, lo que
  elimina la tentación de saltarse `tsc --noEmit` en CI. Antes de saltar desde 5.x,
  revisa deprecaciones puente de TS 6 (como `baseUrl` y target ES5).
- **Node.js 24 LTS (`Krypton`):** *type stripping* sin flag útil para scripts y tooling
  (nunca reemplaza `tsc --noEmit` ni soporta `enum`/namespaces con código runtime) y
  `AsyncContextFrame` por defecto para propagar `traceId`/tenant en `AsyncLocalStorage`.
- **Zod v4:** menor bundle y parseo mucho más rápido; usa `zod/mini` (~1.9–2.4 KB gz)
  en cliente y `z.toJSONSchema()` nativo (OpenAPI/LLMs/MCP). **Ojo:** `z.compile()`
  (v4.5) usa `new Function()` (+~7 KB gz) y choca con CSP estricta sin `'unsafe-eval'`.
- **Go 1.25 `testing/synctest`:** reloj virtual y burbujas de goroutines para eliminar
  tests concurrentes *flaky*.
- **Java 25 / Spring Framework 7 `JSpecify`:** *null-safety* estándar con
  `org.jspecify.annotations.*` (sustituye semánticas JSR-305).

---

## 5. Desplegar sin miedo

- **Pequeño y frecuente.** Un despliegue grande concentra riesgo y hace imposible
  saber qué lo rompió. Diez cambios pequeños se diagnostican; uno enorme, no.
- **Separa desplegar de activar.** El código sale apagado detrás de una bandera y
  se enciende cuando toca. Eso convierte «revertir» (arriesgado, lento) en
  «apagar» (instantáneo).
- **Banderas con dueño y fecha de retirada.** Una bandera olvidada duplica los
  caminos posibles para siempre; veinte banderas hacen que nadie sepa qué
  configuración está corriendo.
- **Progresivo**: primero interno, luego un porcentaje, luego todos — mirando los
  errores entre paso y paso.
- **Sondas de vida y de preparación separadas**, para que un proceso que arranca no
  reciba tráfico.
- **Reversión ensayada.** «Podemos volver atrás» es una hipótesis hasta que se
  prueba una vez. Y ojo: **si el despliegue incluyó una migración destructiva, no
  hay vuelta atrás** — por eso expandir/contraer (`dominio-y-consistencia.md` §9).
- **Un despliegue nunca desloguea a nadie** (`contratos-errores-entrega.md` §5).

---

## 6. Revisiones que sirven

- **Pequeñas.** Un PR de 1 500 líneas recibe «👍»; uno de 150 recibe una revisión
  de verdad. Si el cambio es grande, divídelo en varios que se puedan integrar.
- **Di qué buscas**: «esto toca dinero, mira el redondeo» ahorra media hora.
- **Lo automatizable no se comenta.** Formato, orden de imports y estilo los
  arregla el linter; si aparecen en una revisión, falta una regla.
- **Distingue lo que bloquea de lo que sugieres.** «Esto abre un IDOR» y «yo lo
  llamaría distinto» no son la misma categoría, y mezclarlas hace que se ignoren
  las dos.
- **Pregunta antes de afirmar.** «¿Qué pasa si llega dos veces?» encuentra más
  bugs que «esto está mal».
- **Y revisa el PR como si tuvieras que mantenerlo**, porque probablemente sea así.

---

## 7. Deuda técnica: distínguela de «no me gusta»

**Deuda** es una decisión consciente de hacerlo peor ahora para llegar antes, con
un coste que se paga con intereses. Lo demás son cosas que no te gustan.

- **Anótala donde está** (un comentario con la razón y qué haría falta) y en un
  sitio que se revise. Deuda que sólo vive en la cabeza de alguien no existe.
- **Mídela por lo que cuesta**, no por lo fea que es: «cada cambio de precios toca
  cuatro archivos y ya provocó un incidente» es un argumento; «esto está mal
  estructurado» no.
- **Págala donde duele**, no donde es cómodo. Refactorizar el módulo tranquilo es
  entretenimiento.
- **La regla del campamento**: deja el archivo que tocaste un poco mejor. Sin
  desviarte a reescribirlo: eso es otro PR.
- **Y a veces la respuesta correcta es no pagarla.** Código estable que nadie toca
  no necesita ser bonito.

---

## 8. Nombres, comentarios y lo que de verdad se documenta

- **El nombre es la documentación que nunca se desincroniza.** Si necesitas un
  comentario para explicar qué hace una función, casi siempre es que el nombre está
  mal.
- **Los comentarios explican el PORQUÉ**, no el qué. `// suma 1` es ruido;
  `// el proveedor cuenta desde 1, no desde 0` es oro.
- **El comentario más valioso que existe** es el que explica por qué algo que
  *parece* un error no lo es. Escríbelo siempre: es lo que impide que el próximo
  —persona o agente— lo «arregle».
- **Sé consistente con el idioma**: identificadores y mensajes de commit en
  inglés, texto de producto en el idioma del producto, comentarios en el idioma del
  equipo. Elige y no mezcles dentro de una categoría.
- **Documenta lo que no está en el código**: por qué se eligió esto
  (`decisiones-y-tradeoffs.md` §7), cómo se arranca el proyecto, cómo se despliega,
  qué hacer cuando falla lo típico.
- **Un README que miente es peor que no tenerlo.** Si documentas comandos,
  compruébalos.

---

## 9. Entornos y configuración

- **Todo lo que cambia entre entornos es configuración**; todo lo que no, es
  código. Un `if entorno == "produccion"` esparcido por la lógica es configuración
  disfrazada, y hace que el entorno de pruebas deje de probar lo que se despliega.
- **Se valida al arrancar**, y el arranque falla si falta lo esencial.
- **Ningún default de desarrollo en el repositorio** para nada sensible.
- **Los entornos se parecen lo suficiente** como para que pasar la prueba
  signifique algo: mismas versiones, mismas migraciones, misma forma de datos
  (aunque sintéticos).
- **Los datos de producción no bajan a desarrollo** (`gaspar`,
  `datos-personales-y-operacion.md` §8).

---

## 10. Que el sistema pueda contarte qué le pasa

Sin esto, cada incidente se investiga leyendo código y adivinando — y una hipótesis
plausible pero falsa cuesta días.

- **Registro estructurado** con identificador de correlación por petición, que
  atraviese todas las capas.
- **El arranque dice qué cargó**: versión, integraciones configuradas, migración
  aplicada. Sin volcar secretos.
- **Los trabajos programados registran cuándo corrieron y qué hicieron.** Un cron
  silencioso que lleva semanas fallando es indistinguible de uno que funciona.
- **Errores agrupados**, no una lista plana: lo importante es «esto pasa 400 veces
  al día», no un evento suelto.
- **Métricas del negocio, no sólo de la máquina**: cuántas operaciones entraron,
  cuántas fallaron, cuánto tardó la pantalla principal. La CPU no te avisa de que
  los pagos dejaron de entrar.
- **Una alerta sin destinatario no es una alerta**, y una que salta a diario ya no
  la lee nadie.
- **Agentes IA y MCP:** adopta las **OpenTelemetry GenAI Semantic Conventions**
  (`open-telemetry/semantic-conventions-genai`, spans `invoke_agent`/`chat`/`execute_tool`
  y MCP/A2A) **siempre tras un wrapper propio** (siguen en estado *Development*) y
  **censurando PII/prompts sensibles en origen** antes de emitir atributos de contenido.

---

## 11. Al cerrar un bloque de trabajo

Un archivo corto por bloque vale más que un documento largo que nadie mantiene.
Lo que sirve dentro de seis meses no es la lista de cambios —eso está en el
historial—, sino:

- **Qué se hizo y qué se dejó fuera**, explícitamente.
- **Las decisiones raras y su porqué.** «Esto parece un bug y no lo es, porque…»
- **Las trampas encontradas**, para que el siguiente no las pise.
- **Qué habría que hacer después**, si algo quedó a medias.

**Y reporta el resultado con honestidad**: si algo no se pudo verificar, se dice.
Un informe que declara todo terminado sin la lista de lo que no se comprobó se lee
como si lo hubiera comprobado todo.
