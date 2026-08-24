# Referencia — Medición: cómo se encuentra el cuello de verdad

Esta referencia va primero porque **todo lo demás depende de ella**. Un pase de
optimización que empieza cambiando código es un pase de adivinación.

---

## 1. La pregunta que hay que responder

> De los N milisegundos que tarda esta operación, ¿cuántos son base, cuántos
> backend, cuántos red y cuántos render?

Hasta tener ese reparto, cualquier cambio es una apuesta. Y el reparto sorprende
casi siempre.

**Un caso completo, con el desglose real:** una pantalla de informes tardaba más
de un segundo. La hipótesis era la base. La medición dijo:

```
base de datos     31 ms      ← el plan era correcto; no faltaba ningún índice
backend           40 ms
red            1.100 ms      ← 13,6 MB de payload
render           ~70 ms
```

El arreglo fue mover la agregación a SQL y dejar de mandar filas: **2,1 KB**. Un
índice no habría cambiado nada.

---

## 2. Medir el reparto — el método barato que siempre funciona

No hace falta un perfilador para empezar. Hace falta **restar**:

1. **Un endpoint trivial** que no toca nada (`/health`) → eso es la red pura y el
   coste fijo del framework.
2. **El mismo endpoint con una consulta trivial** (`SELECT 1`) → la diferencia es
   el viaje a la base.
3. **El endpoint real** → la diferencia con el anterior es el trabajo propio.
4. **En el navegador**, el tiempo desde la respuesta hasta que se pinta.

Con esos cuatro números el cuello queda localizado en cinco minutos, y descartas
las hipótesis caras antes de perseguirlas.

**El paso 2 es el que más veces cambia el diagnóstico.** Si un `SELECT 1` cuesta
99 ms, el problema es geográfico y ninguna optimización de consulta lo va a tocar.

---

## 3. Base de datos

```sql
-- El plan REAL, con tiempos y con buffers
explain (analyze, buffers, format text) <la consulta>;
```

Qué mirar, en orden:

- **`actual time` de la raíz** — el total real, no el estimado.
- **La diferencia entre `rows` estimadas y reales.** Un factor de 100 significa
  estadísticas desactualizadas (`ANALYZE`) y un plan elegido con información
  falsa.
- **`Seq Scan` sobre una tabla grande con un filtro selectivo** → falta un índice,
  o el que hay no cubre el orden de los predicados.
- **Nodos que aparecen varias veces** → una CTE que se está reevaluando
  (`capa-datos.md` §4).
- **`Buffers: read`** alto → no está en caché; puede ser tamaño, no plan.

Y el catálogo, que responde preguntas que el plan no:

```sql
-- Consultas más caras acumuladas (requiere pg_stat_statements)
select calls, round(mean_exec_time::numeric,1) as media_ms,
       round(total_exec_time::numeric) as total_ms, query
  from pg_stat_statements order by total_exec_time desc limit 20;

-- Índices que nadie usa: coste de escritura sin beneficio
select relname, indexrelname, idx_scan
  from pg_stat_user_indexes where idx_scan = 0 order by 1;

-- Tablas que se escanean enteras
select relname, seq_scan, seq_tup_read, idx_scan
  from pg_stat_user_tables order by seq_tup_read desc limit 20;
```

**`total_exec_time`, no `mean_exec_time`.** Una consulta de 5 ms que corre 200.000
veces cuesta más que una de 900 ms que corre tres veces al día.

---

## 4. Backend

- **Registra la duración por petición** con la ruta, y agrégala por percentil. El
  **p95**, no el promedio: el promedio esconde justo los casos que la gente
  reporta.
- **Cuenta los viajes a la base por petición.** Es el número que más veces explica
  una latencia rara, y casi nadie lo mira. Un contador por petición en el
  registro basta.
- **Mide el tamaño de la respuesta.** Un endpoint que devuelve megas es un
  problema aunque su tiempo de servidor sea excelente.
- **Instrumentación temporal detrás de una bandera, apagada por defecto.** Dejarla
  encendida en el camino caliente convierte la herramienta de diagnóstico en parte
  del problema.

```bash
# Tiempo total, tiempo hasta el primer byte y tamaño, sin herramientas
curl -s -o /dev/null -w 'total %{time_total}s  ttfb %{time_starttransfer}s  bytes %{size_download}\n' \
     "$BASE/api/ruta"
```

**Correlaciona.** Un identificador de petición que aparezca en el log del
frontend, en el del backend y en el de la base convierte «va lento a veces» en una
traza concreta.

---

## 5. Frontend

### Lo primero: ¿de dónde salió el tiempo?
- **Pestaña de red**: cuántas peticiones, en qué orden, cuáles se bloquean entre
  sí, y **cuánto pesa cada una**.
- **Cuidado**: en rutas renderizadas en el servidor, **las llamadas al backend no
  aparecen en la pestaña de red del navegador** — las hace el servidor. Buscarlas
  ahí y no encontrarlas no prueba nada; hay que mirar el log del servidor.
- **Perfil de rendimiento** durante la interacción lenta: fotogramas largos,
  `Recalculate Style`, `Layout`, `Paint`, `Composite`.
- **Capas**: si algo debería animarse en GPU y aparece repintando, es un
  `filter`/`box-shadow` animado o falta promoción de capa.

### Medir animación: por lotes, nunca por operación
`performance.now()` está **deliberadamente engrosado** (del orden de 100 µs) como
defensa contra ataques de temporización. Medir una sola operación de microsegundos
devuelve ruido o cero.

```js
const t0 = performance.now();
for (let i = 0; i < 10_000; i++) hacerLaOperacion();
const porOperacion = (performance.now() - t0) / 10_000;
```

### El bundle
```bash
# ¿Qué entró realmente?
npx source-map-explorer dist/**/*.js       # o el analizador del framework
grep -roE "https?://[a-zA-Z0-9._-]+" dist/ | sort -u   # y qué hosts se publicaron
```

---

## 6. La regla de las dos veces

**Si el mismo síntoma visual o de rendimiento reaparece por segunda vez, deja de
razonar sobre el código y mídelo en el entorno real.**

Razonar sobre CSS, sobre el orden de las reglas o sobre lo que «debería» estar
aplicándose falla exactamente en el caso interesante: cuando lo que se sirve no es
lo que está en el archivo. Abre las herramientas, mira los estilos computados,
mira el CSS servido.

Corolario: **verifica el artefacto servido, no el fuente.** Un parche aplicado por
texto puede no haber coincidido, un build puede estar cacheado, un contenedor
puede llevar la versión anterior. Comprobarlo cuesta un minuto.

---

## 7. Antes y después — el formato del informe

```
<operación>
  antes:   <p95> · <payload> · <nº de peticiones> · <viajes a la base>
  después: <p95> · <payload> · <nº de peticiones> · <viajes a la base>
  cambio:  <una frase>
  no se tocó: <lo que se descartó, con su medición>
```

La última línea es tan importante como las otras: **«no se tocaron los índices,
el plan ya era correcto en 31 ms»** impide que el siguiente vuelva a perseguir esa
hipótesis.

---

## 8. Errores de medición que dan diagnósticos falsos

| Error | Qué produce |
|---|---|
| Medir el promedio | Esconde el p95, que es lo que la gente reporta |
| Medir en local | Sin la latencia real entre regiones, el cuello desaparece |
| Medir una vez | Ruido; mide varias y quédate con la distribución |
| Medir con la caché caliente | Números que nadie experimenta en el primer uso |
| Medir con datos de juguete | Un `Seq Scan` sobre 50 filas es instantáneo y sobre 5 M no |
| Confiar en la pestaña de red con render en servidor | Las llamadas no pasan por ahí |
| Creer una hipótesis que no explica un hecho conocido | Si no explica «¿por qué funcionaba antes?», es falsa |

Ese último es el más caro: cuando una explicación no cubre todos los hechos, no se
parchea — **se cambia**.
