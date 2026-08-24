# Referencia — Datos personales, cifrado, copias, registro e incidentes

La parte de la seguridad que no es un exploit: qué guardas, cuánto tiempo, quién
puede verlo, cómo lo recuperas y qué haces el día que algo sale mal.

Se audita menos porque no produce un hallazgo espectacular. Produce los caros.

---

## 1. Minimización: el dato que no guardas no se puede filtrar

Es la única medida de protección de datos con eficacia del 100 %.

Por cada campo personal que el sistema almacena, tres preguntas:

1. **¿Para qué se usa?** Si la respuesta es «por si acaso», bórralo.
2. **¿Hace falta el dato completo?** Casi nunca: para verificar la edad basta
   «mayor de 18»; para el envío basta el código postal; para la tarjeta basta los
   cuatro últimos dígitos y un identificador de la pasarela.
3. **¿Hace falta para siempre?** Si no, tiene fecha de caducidad (§4).

Y dos decisiones de diseño que evitan la mayoría de los problemas:

- **Tokeniza lo sensible.** No guardes el número de tarjeta ni el documento
  completo: guarda la referencia del proveedor y una versión enmascarada para que
  el usuario reconozca cuál es.
- **Separa lo identificable de lo analítico.** Las métricas y el aprendizaje casi
  nunca necesitan saber quién. Si el conjunto de análisis no lleva identidad, deja
  de ser un problema el día que se copia a un portátil.

**Cuidado con la reidentificación**: quitar el nombre no anonimiza. Con fecha,
código postal y sexo se identifica a la mayoría de la gente. Anonimizar de verdad
es difícil; **seudonimizar** (una clave estable sin datos directos, y la tabla de
correspondencia aparte y protegida) es honesto y alcanzable.

---

## 2. Clasificación: no todo el dato vale lo mismo

Etiqueta las tablas y campos, y deja que la etiqueta decida los controles:

| Nivel | Qué es | Qué exige |
|---|---|---|
| **Público** | Ya es público | Nada especial |
| **Interno** | Operación, catálogos | Control de acceso normal |
| **Confidencial** | Datos personales, comerciales | Cifrado en tránsito y reposo, registro de acceso, retención |
| **Restringido** | Salud, financiero, biometría, menores, credenciales | Lo anterior + acceso mínimo, cifrado por campo, doble control, auditoría de lecturas |

**El nivel más alto de una tabla manda sobre la tabla entera** — y sobre cada
copia suya: la de análisis, la de pruebas, la copia de seguridad y el volcado que
alguien se llevó para depurar.

---

## 3. Cifrado: los tres estados, y el que falta

- **En tránsito**: TLS en todo, también **entre servicios internos**. La red
  interna no es de confianza; es sólo una red que no ves.
- **En reposo**: cifrado del disco o de la base. **Protege del robo del disco y
  poco más**: quien tenga credenciales de la base lee todo igual. Es necesario y
  no es suficiente — no lo cuentes como si cubriera más de lo que cubre.
- **Por campo (a nivel de aplicación)**: para lo restringido. Es lo que hace que
  un volcado de la base, una copia de seguridad o un `SELECT` de más **no revelen
  el contenido**.

```python
# Lo restringido se cifra antes de guardarse, con clave que la base no tiene
guardar(usuario_id, cifrar(dato, clave=KMS.dame("pii-v3")))
```

Reglas del cifrado por campo:
- **La clave no vive en la base ni en el repositorio**: gestor de secretos o KMS.
- **Versiona la clave** (`pii-v3`) y guarda con qué versión se cifró cada valor.
  Sin eso, rotar es imposible sin parar el mundo.
- **Piensa en la búsqueda antes de cifrar**: un campo cifrado no se puede filtrar
  ni ordenar. Si hay que buscar por él, guarda además un hash con sal fija
  (HMAC con clave) para igualdad exacta, y asume que rangos y «contiene» se
  pierden.
- **Rotar la clave es una migración coordinada**, con doble lectura (descifra con
  la vieja o la nueva) y re-cifrado por lotes.

---

## 4. Retención y borrado: lo que no se decide, se guarda para siempre

Escribe la política **por tabla**, aunque sea una línea:

```
movimientos        7 años (obligación contable) → después, agregado y borrado del detalle
sesiones           90 días
registros de acceso 12 meses
borradores         30 días desde el último cambio
copias de seguridad 35 días
```

Y después:

- **Que un trabajo la aplique**, y que **registre cuántas filas borró**. Una
  política que nadie ejecuta es una intención.
- **Borrado suave ≠ borrado.** Un `deleted_at` no cumple una petición de supresión:
  el dato sigue ahí. Para el borrado real hace falta un camino aparte, y decidir
  qué se conserva por obligación legal (una factura no se borra) y qué se
  anonimiza en su lugar.
- **Las copias de seguridad también contienen el dato.** No suele exigirse
  reescribirlas, pero sí que **caduquen** y que el dato no reaparezca al
  restaurar. Documenta cómo se maneja.
- **Los derechos del interesado** (acceso, portabilidad, supresión, rectificación)
  necesitan **un camino técnico**, no un correo a soporte. Si no existe, el
  hallazgo es que no existe.

---

## 5. Registros: útiles para investigar, no un segundo almacén de datos

Los registros son de las mayores fugas de datos personales que hay, porque nadie
los piensa como almacenamiento.

**Nunca se registran:** contraseñas, tokens, cookies, claves, números de tarjeta,
documentos de identidad, cuerpos completos de peticiones de autenticación, ni
datos de salud.

- **Censura en el punto de registro**, no después. Un filtro que se aplica al
  visualizar deja el dato en disco.
- **Y censura los errores de validación**: un mensaje que incluye el valor
  rechazado manda la contraseña en claro al registro y a la respuesta.
- **Los registros tienen retención y control de acceso propios.** Suelen vivir en
  un tercero con permisos más laxos que la base — y contienen lo mismo.
- **Registrar el acceso a lo restringido** (quién leyó qué) es lo que permite
  detectar el abuso interno. Es la única defensa contra alguien que tiene permiso
  para mirar pero no motivo.

Lo que sí se registra, siempre: **quién, qué, cuándo, desde dónde, con qué
resultado**, y un identificador de correlación que una las capas.

---

## 6. Copias de seguridad: la única prueba es una restauración

- **Cifradas, con clave distinta de la de producción**, y con permisos propios.
- **Fuera del mismo dominio de fallo**: otra cuenta, otra región. Una copia que se
  borra con las mismas credenciales que el original no protege del caso que más
  importa — el ransomware o el borrado malicioso.
- **Inmutables o con retención bloqueada** si el escenario incluye a alguien con
  acceso administrativo.
- **Probadas.** Una restauración completa, cronometrada, al menos una vez, y
  anotada: cuánto tardó y qué faltó. **Una copia nunca restaurada es una hipótesis.**
- **Conoce tus dos números**: cuánto dato puedes perder (RPO) y cuánto puedes tardar
  en volver (RTO). Si nadie los ha dicho, propónlos: obligan a decidir.

---

## 7. Terceros: su seguridad es tu seguridad

Por cada proveedor con acceso a datos o a tu sistema:

- **Qué datos recibe** y con qué base para recibirlos.
- **Qué permisos tiene**, y si son los mínimos. Una integración de sólo lectura no
  necesita una clave que escribe.
- **Cómo se corta** si hay que cortarlo hoy, y quién puede hacerlo.
- **Qué pasa si su token se filtra**: ése es tu radio de explosión, no el suyo.
- **Los scripts de terceros en tu página ven todo lo que ve el usuario** —
  formularios incluidos. Cada etiqueta de analítica o chat es una decisión de
  seguridad, no de marketing.

Y en la otra dirección: **cuando tu sistema envía datos a un tercero, eso es una
publicación.** Puede quedar cacheada o indexada aunque después se borre.

---

## 8. Acceso humano a producción

El vector que ninguna auditoría de código encuentra:

- **Nadie consulta producción con credenciales compartidas.** Acceso nominal, o no
  hay a quién atribuir nada.
- **Acceso temporal y justificado** para lo administrativo, mejor que permanente.
- **Los datos de producción no se copian a desarrollo.** Si hace falta volumen
  realista, se genera o se anonimiza — y el proceso de anonimización se revisa,
  porque «quitamos el nombre» no basta (§1).
- **Las consultas manuales sobre datos restringidos se registran.**

---

## 9. Detección: si nadie mira, la primera noticia viene de fuera

Define **qué eventos importan** y qué pasa cuando ocurren:

| Evento | Por qué importa |
|---|---|
| Ráfaga de fallos de autenticación | Fuerza bruta o relleno de credenciales |
| Un 403 repetido desde una misma sesión | Alguien probando lo que no es suyo |
| Descarga inusual de volumen | Extracción masiva |
| Cambio de rol, de correo o de segundo factor | Toma de cuenta en curso |
| Acceso a datos restringidos fuera de horario | Abuso interno |
| Despliegue o cambio de configuración | Contexto para todo lo demás |

**Una alerta sin destinatario no es una alerta.** Cada una necesita a quién avisa y
qué se espera que haga. Y **separa el error de entrada del fallo real** en el
monitoreo: si son indistinguibles, un atacante infla las alertas barato y esconde
lo importante dentro del ruido.

---

## 10. El día del incidente

Escribirlo antes cuesta una hora; improvisarlo cuesta días y confianza.

1. **Quién decide.** Una persona, con suplente. No un comité a las 3 de la mañana.
2. **Cómo se corta**: revocar sesiones, rotar credenciales, desactivar una
   integración, poner el sistema en sólo lectura. **Con los comandos escritos.**
3. **Cómo se preserva la evidencia** antes de reparar: copiar registros, anotar
   horas. Reparar primero borra lo que necesitarás para entender.
4. **Qué se comunica, a quién y en cuánto tiempo.** Muchas normativas fijan
   plazos; y los usuarios afectados merecen saberlo aunque no lo fijen.
5. **Post-mortem sin culpables.** Qué falló en el sistema, no quién se equivocó. La
   pregunta es **por qué fue posible**, y la salida es un cambio, no una promesa.

**Y la rotación es lo primero, no lo último.** Ante la duda de si una credencial se
expuso, se rota. Es barato comparado con la alternativa, y la duda nunca se
resuelve sola.

---

## 11. Checklist

- [ ] Cada campo personal tiene un motivo escrito para existir.
- [ ] Lo sensible está tokenizado o cifrado por campo, con clave versionada fuera
      de la base.
- [ ] Hay política de retención por tabla, y un trabajo que la aplica y lo registra.
- [ ] Existe un camino técnico para acceso, exportación y supresión.
- [ ] Los registros no contienen secretos ni datos personales, y tienen retención.
- [ ] Las copias están cifradas, aisladas y **se restauró una** al menos una vez.
- [ ] Cada tercero tiene permisos mínimos y una forma conocida de cortarlo.
- [ ] El acceso humano a producción es nominal y trazable.
- [ ] Hay alertas con destinatario para los eventos de §9.
- [ ] El plan de incidente está escrito, con los comandos de corte.
