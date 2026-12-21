# Referencia — Decisiones, trade-offs y reintrospección del proyecto

Las demás referencias dicen **qué suele estar bien**. Ésta dice **cómo decidir
cuando la respuesta correcta depende del proyecto** — que es casi siempre.

Un agente que aplica buenas prácticas sin este paso produce un sistema
sobredimensionado o infradimensionado, y en los dos casos con la misma seguridad
en sí mismo.

---

## 1. Antes de proponer nada: ¿qué proyecto es éste?

Ocho preguntas. Se contestan en diez minutos leyendo el repositorio y una
conversación, y cambian **todas** las recomendaciones que vas a dar.

| Pregunta | Por qué cambia la respuesta |
|---|---|
| **¿En qué etapa está?** Buscando encaje / creciendo / maduro / en mantenimiento | En la primera, la velocidad de cambio manda; en la última, la estabilidad |
| **¿Cuánta gente lo mantiene, y por cuánto tiempo?** | Una persona no opera lo que un equipo de ocho sí |
| **¿Qué escala tiene hoy y cuál se espera?** | Filas en la tabla que más crece, no usuarios registrados |
| **¿Qué pasa si se cae una hora?** | Decide cuánta redundancia y cuánto proceso vale la pena |
| **¿Qué pasa si un dato sale mal?** ¿Molesta, cuesta dinero, o es un problema legal? | Decide cuánta validación, auditoría y confirmación |
| **¿Cuánto tiene que durar este código?** Prototipo, campaña de tres meses, diez años | Una decisión reversible en un prototipo es una decisión distinta |
| **¿Qué restricciones no negociables hay?** Presupuesto, proveedor, normativa, región | Lo que no se puede cambiar acota el espacio de verdad |
| **¿Qué duele HOY?** | Es lo único que garantiza que tu trabajo se note |

**Escribe el perfil en una frase** y ponla al principio de tu propuesta:

> «Producto interno, un equipo pequeño manteniéndolo, decenas de usuarios, datos
> sensibles, tiene que durar años, con un proveedor de nube fijo. Lo que duele hoy
> es que cada cambio de esquema rompe algo.»

Con esa frase, «usa microservicios» se descarta solo, y «pon pruebas alrededor del
esquema» se vuelve obvio. **Sin ella, las dos recomendaciones parecen igual de
razonables.**

---

## 2. El marco que más decisiones resuelve: ¿de una vía o de dos?

| | **De dos vías (reversible)** | **De una vía (cara de revertir)** |
|---|---|---|
| Ejemplos | Nombre de una carpeta, biblioteca de UI, formato de log, gestor de estado | Modelo de datos, esquema de multi-tenancy, proveedor de identidad, formato de los identificadores públicos, contrato de un API público |
| Cómo se decide | **Rápido.** Elige la razonable y sigue | **Despacio.** Escribe las alternativas, las consecuencias y la salida |
| Coste de equivocarse | Horas o días | Meses, o una migración con datos en producción |

**El error más caro no es elegir mal: es tratar una decisión de una vía como si
fuera de dos.** Y el segundo más caro es lo contrario — debatir tres días el
gestor de estado mientras el modelo de datos se decide en una tarde sin discutir.

**La pregunta operativa:** «si dentro de seis meses esto está mal, ¿qué cuesta
cambiarlo?». Si la respuesta incluye «migrar datos de producción» o «coordinar con
clientes», es de una vía.

---

## 3. Los cinco criterios para evaluar cualquier opción

Cuando compares dos caminos, no compares funcionalidades. Compara esto:

1. **¿Qué asume que sea cierto?** Toda solución tiene supuestos. Escríbelos: «esto
   asume que un tenant nunca pasa de N registros», «esto asume que el proveedor
   no cambia su API». **Un supuesto escrito es un aviso; uno tácito es una
   sorpresa.**
2. **¿Cuánto cuesta operarlo?** No cuánto cuesta escribirlo. Un servicio más son
   despliegues, monitoreo, secretos, actualizaciones y alguien de guardia. **El
   coste de operación se paga todos los meses; el de escritura, una vez.**
3. **¿Quién va a mantenerlo, y lo entiende?** La mejor arquitectura que el equipo
   no domina rinde peor que una simple que sí. Esto no es condescendencia: es
   ingeniería.
4. **¿Cómo se sale?** Si dentro de un año hay que cambiarlo, ¿qué hace falta?
   Una dependencia sin salida conocida es un compromiso, no una elección.
5. **¿Qué falla primero, y qué pasa cuando falla?** Si no puedes contestar, no has
   terminado de diseñarlo.

Y una regla de humildad: **compara contra «no hacer nada»**. Muchas propuestas
pierden contra el statu quo cuando se les cobra el coste de operación.

---

## 4. Catálogo de decisiones recurrentes

No hay respuestas universales; hay **señales** que inclinan la balanza.

### Monolito modular ↔ servicios
| Empieza monolito modular salvo que… | Señales de que ya toca separar |
|---|---|
| Es lo correcto en el 90 % de los casos | Dos partes con escalas de carga muy distintas |
| Un despliegue, una transacción, un lugar donde depurar | Dos equipos que se bloquean en el mismo despliegue |
| Los módulos con frontera clara se extraen después | Un componente con requisitos de disponibilidad distintos |
**El error clásico:** separar por capas técnicas (un servicio «de base de datos»)
en vez de por dominio. Eso da todos los costes de lo distribuido y ninguno de sus
beneficios.

### SQL ↔ documental ↔ clave-valor
- **Relacional por defecto.** Transacciones, constraints, joins y una consulta
  para lo que no previste. La mayoría de los «necesitamos NoSQL» eran «no sabíamos
  modelar todavía».
- **Documental** cuando la forma varía de verdad por documento y no hay
  relaciones que consultar.
- **Clave-valor** para lo caliente y efímero — **estándar de infraestructura:
  `Valkey` 8 / 9.x (`BSD-3-Clause`)** como *drop-in* compatible con `ioredis` sin
  cambios: en Coolify v4 / Hetzner `valkey/valkey:9.1.5-alpine` o
  `9.2.2-alpine` (siempre parche ≥ 9-dic-2026) con volumen persistente en
  `/data`; en cloud administrado, **AWS ElastiCache for Valkey** o **GCP
  Memorystore for Valkey**. Separa siempre la instancia de caché/rate-limit
  (`allkeys-lru`, 4–8 `io-threads`) de la de colas BullMQ
  (`maxmemory-policy noeviction`, donde los scripts Lua siguen siendo
  single-thread).
- **Y no es exclusivo**: `jsonb` dentro de una tabla relacional cubre la mayoría de
  los casos «flexibles» sin renunciar a nada.

### BaaS ↔ backend propio
Ver `frontera-backend.md`. El resumen: **usa su infraestructura, no su modelo de
aplicación**. Y la decisión de una vía escondida ahí es **quién emite tu sesión**;
cambiar eso después es un rediseño.

### REST ↔ GraphQL ↔ RPC
- **REST** para casi todo: cacheable, sencillo, todo el mundo lo entiende.
- **GraphQL** cuando hay muchos consumidores distintos con necesidades de datos
  muy distintas. **Su coste real no es escribirlo**: es autorizar por campo,
  limitar profundidad y complejidad, y resolver el N+1 (`gaspar`,
  `superficie-expuesta.md` §11).
- **RPC tipado** cuando el cliente y el servidor son tuyos y viven juntos: el
  contrato lo da el compilador y desaparece una clase entera de errores.

### Multi-tenancy: fila, esquema o base
| Modelo | A favor | En contra |
|---|---|---|
| **Columna `tenant_id`** | Simple, barato, una migración para todos | Un `WHERE` olvidado es una fuga |
| **Esquema por tenant** | Aislamiento fuerte, restauración individual | Las migraciones se multiplican |
| **Base por tenant** | Máximo aislamiento, requisitos de residencia | Coste y operación crecen linealmente |
**Es una decisión de una vía**: cambiarla después es migrar todo. Decídela con el
número de tenants esperado y las obligaciones de aislamiento, no con la comodidad
de hoy.

### ORM ↔ SQL a mano
Los dos, y a propósito: **ORM para el CRUD** (rápido, seguro, uniforme) y **SQL
para lo que importa** (informes, agregaciones, cualquier cosa cuyo plan quieras
controlar). Pelearse con el ORM para generar una consulta compleja produce algo
ilegible y más lento que el SQL que estabas evitando.

### Colas ↔ hacerlo en la petición
Encola cuando: tarda, puede fallar y reintentarse, o lo hace un tercero. **No**
encoles lo que el usuario necesita confirmado ya — o entonces necesitas contarle
el estado, que es más trabajo del que ahorraste.

### Monorepo ↔ repos separados
Monorepo si el código se despliega junto o comparte tipos: un cambio, un PR, una
verificación. Separados si los ciclos de vida y los dueños son de verdad
distintos. **La señal de que te equivocaste**: PRs que hay que coordinar entre
repos para no romper nada.

### Tipado estricto
**Sí, desde el primer día.** Es la decisión con mejor relación coste/beneficio que
existe, y activarla después sobre un código grande es un proyecto en sí mismo.
El corolario: **un cast no es una validación** — en la frontera se comprueba la
forma en tiempo de ejecución (`contratos-errores-entrega.md` §1).

### Construir ↔ comprar
Compra lo que **no es tu producto**: pagos, correo, autenticación federada,
observabilidad, búsqueda. Construye lo que **te distingue**. Y en los dos casos,
contesta el criterio 4: cómo se sale.

---

## 5. Las trampas del razonamiento

Reconócelas en tu propia propuesta antes de que las reconozca otro:

- **Culto al cargo.** «Lo hacen las grandes plataformas» — que tienen mil
  ingenieros y tu problema no. Copiaron la solución sin el problema.
- **Optimización prematura de la arquitectura.** Prepararse para una escala que no
  llegó, pagando complejidad todos los días desde hoy.
- **Currículum como criterio.** Elegir por lo que apetece aprender. Legítimo como
  motivación, inaceptable como argumento — y si es el motivo, dilo.
- **No inventado aquí.** Reescribir algo resuelto y mantenerlo para siempre.
- **Inventado aquí.** Meter una dependencia enorme para veinte líneas de lógica.
- **Falacia del coste hundido.** «Ya llevamos tres meses con esto» no es un
  argumento sobre el futuro.
- **Abstraer con un solo caso.** La abstracción correcta se ve con el segundo o el
  tercero; con el primero se inventa, y casi siempre mal.
- **Simetría estética.** Hacer que todo se parezca aunque los problemas no se
  parezcan.
- **La respuesta única.** Una recomendación sin alternativa considerada es una
  preferencia disfrazada de conclusión.

---

## 6. Cuándo NO decidir todavía

Aplazar es una decisión legítima **si se hace explícita**:

- Cuando falta la información que cambiaría la respuesta, y llegará pronto.
- Cuando el coste de esperar es menor que el de equivocarse.
- Cuando puedes **encapsular** la decisión detrás de una frontera para que
  cambiarla después sea barato — la técnica que convierte una decisión de una vía
  en una de dos.

Lo que no vale es aplazar sin escribirlo: eso no es aplazar, es que la decisión la
tomó el primero que escribió código.

---

## 7. Escribe la decisión, no sólo el código

Una decisión de una vía se documenta en el repositorio, corto y en el momento:

```markdown
# ADR 007 — Aislamiento multi-tenant por columna

**Fecha** 2026-01-15 · **Estado** aceptada
**Contexto** Esperamos decenas de tenants, no miles. Equipo reducido.
             Sin requisitos de residencia de datos por cliente.
**Decisión** `tenant_id` en cada tabla, filtro plegado en toda consulta,
             y un helper único que lo aplica.
**Alternativas** Esquema por tenant (descartada: multiplica las migraciones
             para un beneficio que hoy no necesitamos).
**Consecuencias** Un `WHERE` olvidado es una fuga → regla de lint que prohíbe
             el acceso directo al repositorio, y prueba cruzada obligatoria.
**Cómo se revisa** Si superamos ~200 tenants o aparece un requisito de
             residencia, se reabre.
```

Lo valioso a seis meses vista no es la decisión —eso se ve en el código—: es
**qué se descartó y por qué**, y **qué la invalidaría**. Sin esa última línea,
nadie sabe nunca si sigue siendo válida.

### Arquitectura viva (repos medianos y grandes)
Para mantener visibilidad sin caja negra cuando el sistema crece más allá de un
puñado de módulos:
- **`LikeC4` (`docs/architecture/*.c4`)**: diagramas de arquitectura como código,
  sincronizados en hitos mayores y validados en CI con `npx likec4 build`.
- **`Graphify` (`GRAPH_REPORT.md` / `graph.json`)**: grafo navegable de
  dependencias y relaciones reales del repositorio para detectar acoplamientos
  ocultos antes de refactorizar.

---

## 8. Reintrospección: revisar lo que ya se decidió

Un pase de arquitectura no es sólo diseñar lo nuevo. Es **preguntarse si lo que
hay sigue siendo lo mejor** — y decirlo, aunque nadie lo haya pedido.

### Las señales de que una decisión caducó

| Señal | Qué suele significar |
|---|---|
| El mismo tipo de bug vuelve una y otra vez | La estructura lo permite; parchear casos no lo va a cerrar |
| Todo cambio toca los mismos cinco archivos | Las fronteras están donde no toca |
| Nadie se atreve a tocar un módulo | No hay pruebas, o nadie lo entiende ya |
| Se copia y pega entre módulos | Falta una abstracción que ya se ganó su sitio |
| El «arreglo rápido» tarda tres días | La deuda ya no es un préstamo: es un alquiler |
| Hay dos maneras de hacer lo mismo | Una divergirá; ya está divergiendo |
| Se cumple una regla sin que nadie sepa por qué | O es esencial y hay que escribirla, o caducó y hay que quitarla |
| El proyecto creció un orden de magnitud | Las decisiones se tomaron para otro sistema |

### Cómo se propone un cambio grande sin romper nada

1. **Nombra el problema en términos de coste**, no de gusto: «cada cambio de precios
   toca cuatro sitios y ya nos costó un incidente», no «esto está mal estructurado».
2. **Propón el destino y el camino por etapas**, con valor en cada etapa. Una
   migración que sólo sirve al terminar se abandona a la mitad.
3. **Empieza por dejar de empeorarlo**: que lo nuevo nazca bien mientras lo viejo
   sigue.
4. **Convive**: fachada, adaptador o bandera que permita las dos formas a la vez.
5. **Y ten un criterio de parada.** Si a mitad de camino el beneficio ya está,
   parar es una decisión válida — mejor que terminar por pundonor.

**La regla que gobierna esto:** la mejor arquitectura no es la que dibujarías en
una hoja en blanco. Es **la mejor a la que se puede llegar desde aquí**, con este
equipo, sin parar el negocio.

---

## 9. Lo que entregas

Cuando esta skill produce una recomendación, lleva estas cinco cosas. Sin ellas es
una opinión:

1. **El perfil del proyecto** (§1), en una frase.
2. **La recomendación**, concreta y accionable.
3. **Lo que se descartó y por qué** — al menos una alternativa real.
4. **Los supuestos** que la sostienen, y qué la invalidaría.
5. **El camino**: qué se hace ahora, qué después, y qué no se toca.

Y si el mejor consejo es **«esto ya está bien, no lo toques»**, ése es el
entregable. Decirlo es más valioso que encontrar algo que cambiar para justificar
el pase.
