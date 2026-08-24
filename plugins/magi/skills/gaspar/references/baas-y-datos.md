# Referencia — Capa de datos, BaaS, RLS y almacenamiento

La base de datos es el último sitio donde se puede impedir una fuga, y el primero
que se audita mal — porque «tiene RLS» suena a que está resuelto.

---

## 1. La autorización es del backend, no de la base

**La RLS es una red de seguridad excelente y una defensa primaria frágil.**

Si el backend conecta con un rol que la bypasea (el rol de servicio), la RLS **no
protege nada**: el único aislamiento real es el `WHERE` explícito de cada query.
Verifícalo, no lo asumas.

```sql
-- ¿El rol con el que conecta el backend bypasea RLS?
select rolname, rolbypassrls from pg_roles where rolname = current_user;
-- ¿La política existe, y sobre qué se apoya?
select tablename, policyname, qual from pg_policies where schemaname = 'public';
```

Las dos arquitecturas coherentes son:

**A · La autorización vive en el backend.** El backend conecta con el rol de
servicio, y **ningún cliente alcanza la base**. Entonces hay que quitarle a los
roles públicos el privilegio sobre las tablas, porque si el motor publica HTTP
esas tablas son endpoints:
```sql
revoke all on table public.mi_tabla from public, anon, authenticated;
grant select on table public.mi_tabla to service_role;
```

**B · La RLS es la barrera real.** El backend conecta con el rol del usuario y
**cada transacción setea la variable de sesión** (`SET LOCAL app.tenant_id`). Un
`WHERE` olvidado se convierte en un fallo cerrado, que es la gran ventaja.

**Lo que no es coherente** es la mezcla implícita: RLS activada, backend con rol
de servicio, y nadie seteando nada. Ahí la RLS es decorativa y el equipo cree
tener dos barreras cuando tiene media.

---

## 2. Un motor que publica HTTP publica TODO lo que esté en el esquema expuesto

PostgREST (y por tanto Supabase, y equivalentes) publica **cada tabla y cada
función** del esquema expuesto como endpoint. Una función en `public` es
alcanzable en `/rest/v1/rpc/<nombre>` — la escribiste como detalle interno y es
una ruta pública.

Y una función `SECURITY DEFINER` alcanzable por el rol anónimo **bypasea RLS por
completo**.

### La regla, en la misma migración que la función
```sql
create or replace function public.mi_funcion(p_x text) ...;

revoke all on function public.mi_funcion(text) from public, anon;
grant execute on function public.mi_funcion(text) to service_role;  -- lo que corresponda
```

### `from public` NO alcanza
La plataforma suele traer un `alter default privileges … grant execute on
functions to anon, authenticated, service_role`. Con eso, **cada función nace con
un grant DIRECTO a `anon`** que un `revoke` sobre `PUBLIC` no toca.

Revoca de los roles **por nombre**.

### Y no lo verifiques llamando — esto es lo importante
Una función `SECURITY INVOKER` falla **por dentro** con el mismo `SQLSTATE 42501`
que un `EXECUTE` denegado. Así que **una función abierta se lee como cerrada**.

```sql
-- ✅ contra el catálogo: la única comprobación que dice la verdad
select proname,
       has_function_privilege('anon', oid, 'EXECUTE')          as anon,
       has_function_privilege('authenticated', oid, 'EXECUTE') as autenticado,
       prosecdef                                               as security_definer
  from pg_proc
 where pronamespace = 'public'::regnamespace and prokind = 'f'
 order by prosecdef desc, 1;
```

Sin filas con `anon = true` es el resultado buscado. Lo mismo con
`has_table_privilege` para las tablas.

> **Esta lección es más general que Postgres:** nunca compruebes un permiso
> llamando a la cosa protegida y viendo que falla. Si el fallo interno y el
> permiso denegado son indistinguibles, lo abierto se lee como cerrado.

---

## 3. Un `REVOKE` sobre un objeto ajeno no falla: avisa

Este es el que cuesta más caro, porque el script **se reporta correcto**.

Si el objeto pertenece a otro rol (el esquema de almacenamiento suele pertenecer
a un rol administrativo de la plataforma), un `REVOKE` desde tu rol emite un
**WARNING**, no un error. La migración «corre bien» y no hace nada.

**El desenlace típico:** la migración que cierra el almacenamiento se aplica, no
falla, y el bucket sigue siendo legible y borrable con la clave anónima
indefinidamente. Nadie se entera, porque el despliegue salió verde. Lo único que
lo delata es una verificación posterior contra el catálogo.

**Por eso toda migración de permisos termina con una comprobación que ABORTA:**

```sql
do $$
begin
  if has_table_privilege('anon', 'storage.objects', 'SELECT')
     or has_table_privilege('authenticated', 'storage.objects', 'DELETE') then
    raise exception 'El almacenamiento sigue abierto — el revoke no surtió efecto';
  end if;
end $$;
```

Y comprueba antes quién manda sobre el objeto:
```sql
select relname, pg_get_userbyid(relowner) as dueno, current_user as yo
  from pg_class where relname = 'objects';
```
Si el dueño no coincide con tu rol ni con ninguno que heredes, ese `REVOKE` no
puede funcionar — hay que cerrarlo desde el panel del proveedor.

---

## 4. El almacenamiento de archivos es otra base de datos

Y casi siempre se queda fuera de la auditoría, porque «los archivos» no suenan a
datos.

- **¿Quién puede leer? ¿Quién puede borrar?** Compruébalo con la misma consulta
  del catálogo, con el rol anónimo y el autenticado.
- **URLs firmadas con expiración**, no buckets públicos, para cualquier cosa
  privada. Y una expiración corta: una URL firmada a 7 días es un enlace público
  durante 7 días.
- **La clave del objeto se deriva SIEMPRE de la identidad del servidor.** Si el
  cliente manda la ruta, manda la ruta de otro:
  ```ts
  // ❌ el cliente elige dónde escribe
  const key = `${req.body.userId}/avatar.webp`;
  // ✅ la identidad la pone el servidor, siempre
  const key = `${req.user.id}/avatar.webp`;
  ```
  **Este invariante es load-bearing** si perdiste la policy del bucket como
  segunda barrera (al pasar a rol de servicio). Anótalo donde se escribe, para
  que quien lo lea entienda que no es estilo.
- **Valida el contenido, no la extensión**: tipo real por magic bytes, techo de
  tamaño, y nombre saneado.
- **Sírvelos desde un origen que no ejecute** — un subdominio aparte, o con
  `Content-Disposition: attachment` y `nosniff`.

---

## 5. Migraciones seguras — el formato que no miente

- **Idempotentes.** `if not exists`, `on conflict do nothing`, bloques
  `exception when duplicate_object then null`. Correrlas dos veces no debe
  romper ni duplicar.
- **Sin `begin;`/`commit;` sueltos** si el runner manda los statements en
  peticiones separadas: un `begin;` abre una transacción en una conexión que
  nadie va a usar y da **apariencia de atomicidad sin la atomicidad**.
- **Sin tablas temporales** por el mismo motivo: el estado de sesión no
  sobrevive entre statements.
- **Toda migración de permisos termina verificando**, y la verificación **aborta**
  si el estado no es el buscado (§3).
- **No verifiques con un umbral que el tiempo rompe.** «Ninguna fila de esta
  clase» puede ser cierto hoy por casualidad y reventar la segunda vez que se
  corra. Informa con `raise notice` lo que es informativo; aborta sólo con
  invariantes que deban ser ciertos siempre.
- **Los cambios que rompen datos existentes** (re-cifrar, `NOT NULL` con
  backfill, cambiar formato) son **ventanas coordinadas** con plan de rollback,
  no commits sueltos.

---

## 6. Auditoría — la bitácora que hace explicable un incidente

- **Trigger de auditoría en toda tabla sensible**: quién, qué, cuándo, valor
  anterior y nuevo.
- **Que registre el actor real.** Si todas las escrituras entran por el rol de
  servicio, el actor queda nulo salvo que el backend lo pase explícitamente.
  Pásalo.
- **Al añadir una tabla auditable, engancha el trigger en la misma migración.**
  Lo que no se enganchó ahí no se engancha nunca.
- **Los diffs se calculan al leer**, no al escribir: guardar el diff duplica el
  dato y se desincroniza.

---

## 7. Borrado suave: qué esconde y qué no

La convención de `deleted_at` con lecturas que filtran `is null` es buena, pero
tiene dos aristas de seguridad:

- **Las filas «borradas» siguen ahí.** Si el motor publica la tabla por HTTP y la
  política no filtra `deleted_at`, se leen. La política tiene que filtrarlo
  también, no sólo el backend.
- **Las tablas hijas siguen la visibilidad del padre.** Las líneas de un
  documento borrado con `using (true)` se siguen leyendo — el borrado suave
  dejaría de esconder los importes, que es la mitad de lo que esconde.

---

## 8. Lista de verificación de la capa de datos

```sql
-- 1 · Nada legible por el rol anónimo
select tablename from pg_tables where schemaname='public'
   and has_table_privilege('anon', schemaname||'.'||tablename, 'SELECT');

-- 2 · Nada escribible por el rol autenticado (si la autorización es del backend)
select tablename from pg_tables where schemaname='public'
   and (has_table_privilege('authenticated', schemaname||'.'||tablename, 'INSERT')
     or has_table_privilege('authenticated', schemaname||'.'||tablename, 'UPDATE')
     or has_table_privilege('authenticated', schemaname||'.'||tablename, 'DELETE'));

-- 3 · Ninguna función de public alcanzable desde afuera
select proname, prosecdef from pg_proc
 where pronamespace='public'::regnamespace and prokind='f'
   and has_function_privilege('anon', oid, 'EXECUTE');

-- 4 · RLS activa donde debe, y con política
select c.relname, c.relrowsecurity,
       (select count(*) from pg_policies p where p.tablename = c.relname) as politicas
  from pg_class c join pg_namespace n on n.oid = c.relnamespace
 where n.nspname='public' and c.relkind='r' order by c.relrowsecurity, 1;

-- 5 · El almacenamiento
select has_table_privilege('anon','storage.objects','SELECT')          as anon_lee,
       has_table_privilege('authenticated','storage.objects','DELETE') as auth_borra,
       (select count(*) from pg_policies
         where schemaname='storage' and tablename='objects')           as politicas;
```

Las cinco tienen una respuesta esperada. Escríbela al lado, y guarda el script en
el repositorio: es lo que convierte «creo que está cerrado» en «se comprobó el
día X y da esto».
