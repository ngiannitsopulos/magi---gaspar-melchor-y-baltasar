# Referencia — Modelo de amenaza: pensar antes de auditar

Una lista de comprobación aplicada sin criterio produce dos fallos a la vez:
**gasta esfuerzo donde no hay riesgo** y **deja fuera lo que sí lo tiene**, porque
lo específico de este sistema no estaba en la lista de nadie.

Esta referencia es la que evita las dos. Se hace **antes** del inventario de rutas
y ocupa media hora.

---

## 1. Las cinco preguntas

Contéstalas por escrito, con nombres concretos del sistema que tienes delante. Si
no puedes contestarlas, todavía no entiendes lo que estás auditando.

### 1 · ¿Qué es lo que de verdad hay que proteger?
No «los datos». **Nombra la joya**: el saldo, la historia clínica, el listado de
clientes, la capacidad de emitir un pago, la reputación de un dominio, la clave
que firma. Casi siempre son dos o tres cosas, y casi nunca están todas en la misma
tabla.

Ordénalas por lo que costaría perderlas. Ése es el orden en que vas a auditar.

### 2 · ¿Quién quiere llegar a eso, y qué puede hacer ya?
Un adversario se define por **lo que tiene**, no por su intención:

| Perfil | Lo que ya posee | Lo que buscas que NO pueda |
|---|---|---|
| **Desconocido en internet** | Nada | Alcanzar cualquier dato o acción |
| **Usuario legítimo curioso** | Una cuenta válida | Ver o tocar lo de otro (IDOR, cross-tenant) |
| **Usuario malicioso** | Una cuenta y tiempo | Escalar privilegios, abusar de cuotas, extraer en masa |
| **Empleado / interno** | Acceso amplio por su trabajo | Actuar sin dejar rastro atribuible |
| **Tercero comprometido** | Una integración con permisos | Que su compromiso sea el tuyo |
| **Automatizado / bot** | Escala, no astucia | Enumerar, rellenar credenciales, agotar recursos |

**El perfil que casi todo el mundo se salta es el segundo.** Es el más probable y
el que produce las brechas más embarazosas, porque pasa la autenticación sin
esfuerzo.

### 3 · ¿Por dónde entra algo que no controlas?
Dibuja las **fronteras de confianza**: cada punto donde un dato cruza de un lado
que no controlas a uno que sí.

- El navegador → tu servidor
- Un webhook de un tercero → tu servidor
- Un archivo que alguien sube
- Una respuesta de una API externa que tratas como verdad
- Un correo, un mensaje, un archivo importado
- **Lo que produce un modelo de IA**, si algo actúa sobre ello
- Otro servicio interno — sí, también: la confianza en la red interna es la
  suposición que convierte una intrusión pequeña en total

**En cada frontera, la pregunta es la misma:** ¿qué pasa si lo que cruza es
hostil, está mal formado o es enorme?

### 4 · ¿Cuál es el radio de explosión de cada credencial?
Haz la lista de credenciales del sistema y, para cada una, escribe **qué abre si se
filtra**:

| Credencial | Qué abre | Cómo se rota | Quién se entera |
|---|---|---|---|
| Clave de firma de sesión | Suplantar a cualquiera | ? | ? |
| Rol de servicio de la base | Todo, sin RLS | ? | ? |
| API key del proveedor de pagos | Mover dinero | ? | ? |

Las columnas vacías son hallazgos. **Una credencial que no sabes rotar es una
credencial que, el día que se filtre, no vas a rotar.**

Y la pregunta incómoda: **¿hay alguna que abra todo?** Si la respuesta es sí,
ése es el diseño a cambiar, por encima de cualquier cabecera que falte.

### 5 · ¿Qué se puede aceptar?
No todo hallazgo se arregla, y decirlo es parte del trabajo profesional. Un riesgo
se acepta cuando **alguien con autoridad lo acepta por escrito**, con:

- Qué puede pasar, y a quién.
- Por qué no se arregla ahora (coste, ventana, dependencia).
- Qué lo compensa mientras tanto (monitoreo, límite, alerta).
- Cuándo se revisa.

Un riesgo aceptado y escrito es gestión. Un riesgo aceptado en silencio es un
incidente con retraso.

---

## 2. Las seis preguntas que descubren lo específico de este sistema

La lista estándar cubre lo que le pasa a todo el mundo. Estas seis descubren lo
que le pasa **a éste**:

1. **¿Qué acción de este sistema es irreversible?** Pagar, borrar, enviar,
   publicar, firmar. Lo irreversible merece confirmación, límite de tasa,
   registro con actor y, a menudo, un segundo factor.
2. **¿Qué dato es interesante en masa aunque no lo sea de uno en uno?** Un correo
   no vale nada; el listado completo de correos de tus clientes, sí. La defensa no
   es el control de acceso: es el **límite de extracción** (paginación acotada,
   límite de tasa, detección de barrido).
3. **¿Dónde hay confianza implícita entre dos partes tuyas?** «Esto lo llama sólo
   el frontend», «este endpoint es interno», «esta cola sólo la escribe el cron».
   Cada una de esas frases es una suposición sin comprobar.
4. **¿Qué pasa si dos peticiones llegan a la vez?** Canjear el mismo cupón, retirar
   el mismo saldo, aceptar la misma invitación. Los fallos de concurrencia rara
   vez aparecen en las listas de seguridad y se explotan con un script de diez
   líneas.
5. **¿Qué diferencia hay entre lo que la interfaz permite y lo que el API
   permite?** Todo lo que la pantalla esconde pero el endpoint acepta es superficie
   real. La interfaz **nunca** es un control.
6. **¿Qué se rompería si el proveedor X desapareciera o mintiera?** No es
   disponibilidad: es qué decisiones tomas creyendo lo que te dice un tercero.

---

## 3. Calibrar: no todo sistema merece lo mismo

Aplicar el mismo rigor a una herramienta interna de 20 personas que a una
plataforma pública con datos financieros es un error en las dos direcciones.
Sitúa el sistema:

| Dimensión | Preguntas | Efecto en el pase |
|---|---|---|
| **Exposición** | ¿Internet abierto, VPN, red interna? | Define la superficie que hay que inventariar |
| **Sensibilidad** | ¿Dinero, salud, menores, datos personales, secretos comerciales? | Sube el listón de cifrado, registro y retención |
| **Multi-tenancy** | ¿Los datos de un cliente pueden verse desde otro? | Hace del aislamiento la prioridad nº 1 |
| **Reversibilidad** | ¿Se puede deshacer un daño? | Decide cuánta confirmación y cuánta auditoría |
| **Obligaciones** | ¿Hay normativa, contrato o auditoría externa? | Convierte recomendaciones en requisitos |
| **Equipo** | ¿Quién va a operar esto? | Una defensa que nadie mantiene se degrada sola |

**El resultado de calibrar es una frase**, y conviene escribirla:

> «Plataforma pública, multi-tenant, con datos financieros de terceros, operada por
> un equipo reducido. El aislamiento entre clientes y la trazabilidad de las operaciones
> irreversibles mandan sobre todo lo demás; lo que no podamos operar, no lo
> instalamos.»

Esa frase decide, después, cada discusión de prioridades del pase.

---

## 4. Defensa en profundidad — y su versión falsa

**Defensa en profundidad de verdad**: varias barreras **independientes**, de modo
que fallar una no abre el paso. El guard del API, el filtro en la consulta, el
permiso de la base y la política de la tabla son cuatro cosas distintas.

**La versión falsa**: cuatro barreras que dependen de la misma suposición. Si las
cuatro confían en que `tenant_id` viene bien resuelto del token, **es una barrera
repetida cuatro veces**.

La comprobación: para cada defensa, pregunta **qué la haría fallar**. Si dos
defensas fallan por la misma causa, cuenta una.

Y su corolario: **cuando quites una barrera, mira quién dependía de ella.** Pasar
de la conexión del usuario a una de servicio elimina la política de la base como
segunda red — lo que quedaba sosteniendo el invariante ahora es una sola línea de
código, y hay que anotarlo donde se escribe.

---

## 5. Lo que casi siempre falta cuando el modelo no se hizo

Estos hallazgos aparecen sistemáticamente en sistemas donde nadie se hizo las
preguntas de arriba:

- **Nadie sabe qué credenciales existen** ni cuáles se han filtrado alguna vez.
- **La acción irreversible no tiene registro con actor**, así que un abuso interno
  es inatribuible.
- **No hay límite de extracción**: un usuario legítimo puede descargarse todo.
- **El endpoint «interno» es alcanzable** desde fuera y nadie lo había comprobado.
- **No hay plan de incidente**: quién decide, a quién se avisa, cómo se corta el
  acceso, cómo se comunica. Improvisar eso a las 3 de la mañana sale caro.
- **No hay forma de saber que pasó algo**: sin registro y sin alerta, la primera
  noticia de una intrusión llega de fuera.

---

## 6. El entregable

Media página, al principio del informe. No es burocracia: es lo que hace que la
auditoría se pueda repetir y discutir.

```markdown
## Modelo de amenaza — <sistema>, <fecha>

**Qué protegemos** (por prioridad): 1) … 2) … 3) …
**Contra quién**: perfiles relevantes y qué posee cada uno
**Fronteras de confianza**: lista de entradas no confiables
**Credenciales y radio de explosión**: tabla
**Calibración**: la frase de §3
**Riesgos aceptados**: con dueño, compensación y fecha de revisión
**Fuera de alcance de este pase**: y por qué
```

La última línea importa tanto como las demás. **Un informe que no dice qué no
miró se lee como si lo hubiera mirado todo.**
