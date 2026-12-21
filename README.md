# Admin App

Aplicación de administración hecha en **Flutter** (Material 3) sobre **Supabase**. Sirve para gestionar negocios, sus canales (ICC), los usuarios administradores y los webhooks de Botpress, incluyendo el consumo de IA de cada webhook en tokens, porcentaje y dólares.

## Funcionalidades

La app tiene tres pestañas en la barra inferior.

### Negocios
- Crear, editar, activar/desactivar y eliminar negocios.
- En cada negocio se muestra desde Supabase el plan comercial y el uso activo:
  ICC habilitados, bots únicos activos asociados a esos ICC y páginas web activas.
- Al tocar un negocio se abre su detalle, que tiene dos pestañas:
  - **Miembros:** crear un administrador nuevo, vincular un usuario existente, cambiar su rol (`owner`, `admin`, `staff`) o quitarlo del negocio.
  - **ICC:** agregar, editar y eliminar los ICC del negocio (relación `business → icc`). Cada tarjeta muestra canal, teléfono, estado, última ejecución y el **ID del ICC**, que se copia al tocarlo.
- El menú de cada negocio tiene un acceso directo **ICC** que abre el detalle en esa pestaña.

### Usuarios
- Listar, crear, editar y eliminar usuarios. La contraseña se hashea en el servidor mediante una función RPC de Supabase.

### Webhooks
- Lista **en tiempo real** (Supabase Realtime): el webhook activo aparece en una tarjeta destacada y los inactivos en filas compactas.
- Anillo de uso por conteo de mensajes (`count` contra `limited_count - margin_count`).
- Panel **Uso de IA** con:
  - Porcentaje de uso de tokens.
  - Dólares gastados, restantes y presupuesto.
  - Tokens usados contra el límite, punto de bloqueo y periodo.
  - Aviso cuando se alcanza el límite de tokens.
- Crear, editar, activar/desactivar, reiniciar el contador, reiniciar los tokens y eliminar.

## Requisitos

- Flutter **3.27 o superior** (el código usa `Color.withValues` y expresiones `switch` de Dart 3).
- Un proyecto de Supabase con las tablas descritas más abajo.
- Una versión reciente de `supabase_flutter` (la inicialización usa el parámetro `publishableKey`).

## Configuración

Todo lo que debes cambiar está en la clase `Config` de `lib/main.dart`:

| Valor | Descripción |
|---|---|
| `supabaseUrl` | Settings → API → Project URL |
| `supabaseKey` | Clave de Supabase (ver la sección de seguridad) |
| `createUserRpc`, `rpcName`, `rpcEmail`, `rpcPassword` | Nombre de la función RPC que crea usuarios y sus parámetros (`create_user_with_password`, `p_full_name`, `p_email`, `p_password`) |
| `ownerRole` | Rol que se asigna al crear un administrador de negocio (`owner`) |

Para el presupuesto de IA, cambia la constante `aiBudgetUsd` al inicio de `lib/data.dart` (por defecto `5.0`, el crédito mensual gratuito de Botpress).

Para ejecutar:

```bash
flutter pub get
flutter run
```

## Base de datos

```
businesses 1 ──< icc                 (icc.business_id)
icc >── bots                         (icc.bot_id)
businesses 1 ──< business_pages      (business_pages.business_id)
businesses >──< users                (tabla intermedia business_users, con el rol)
webhooks                             (independiente)
```

### `webhooks`

| Columna | Tipo | Uso |
|---|---|---|
| `id` | int8 | Identificador |
| `name`, `email`, `url` | text | Datos del webhook |
| `status` | bool | Activo o inactivo |
| `date` | timestamptz | Fecha |
| `count`, `limited_count`, `margin_count` | int4 | Conteo de usos, límite y margen de seguridad |
| `tokens_used` | int8 | Tokens consumidos en el periodo |
| `tokens_limit` | int8 | Límite de tokens (**0 = sin límite**) |
| `tokens_margin` | int8 | Colchón: se bloquea en `tokens_limit - tokens_margin` |
| `tokens_blocked` | bool | `true` cuando alcanzó el límite |
| `tokens_period` | text | Mes al que pertenece `tokens_used`, por ejemplo `2026-10` |

### `icc`

| Columna | Tipo | Obligatoria |
|---|---|---|
| `id` | uuid | Sí |
| `business_id` | uuid | Sí |
| `channel` | text | Sí |
| `status` | text | Sí |
| `config` | jsonb | Sí (la app guarda `{}`) |
| `created_at`, `updated_at` | timestamptz | Sí |
| `name`, `external_id`, `phone_number` | text | No |
| `last_run_at` | timestamptz | No |
| `bot_id` | uuid | No |

### Otras tablas que usa la app

- `businesses`: `id`, `name`, `description`, `phone`, `email`, `address`, `is_active`, `created_at`, `updated_at`, `ruc`.
- `users`: `id`, `full_name`, `email`, `phone`, `avatar_url`.
- `business_users`: `id`, `user_id`, `business_id`, `role`.
- `businesses.plan_stage`: plan activo (`1` prueba local, `2` nube, `3` personalizado).
- `businesses.contracted_channels`: cantidad de ICC contratados.
- `businesses.website_contracted`: extra de página web habilitado por el administrador general.
- `bots`: se relaciona con el negocio mediante `icc.bot_id`; el panel cuenta bots únicos con `status = 'active'`.
- `business_pages`: página del negocio; el panel cuenta las filas con `is_active = true`.

Para acelerar el resumen del administrador, ejecuta `lib/migrations/admin_business_usage.sql`
después de las migraciones de planes y páginas de la aplicación principal.

### Requisitos en Supabase

- **Realtime** habilitado para la tabla `webhooks` (la lista se actualiza sola).
- **Políticas RLS** que permitan leer, insertar, actualizar y borrar en las tablas anteriores. Sin ellas verás el error "Sin permisos".
- La función RPC de creación de usuarios.

## Límite de IA por tokens

La app **muestra y edita** el consumo; quien lo **suma** es el backend (el endpoint `save-message`), que llama a la función SQL `add_webhook_token_usage` cada vez que Botpress envía un mensaje con `tokenUsage`.

Para instalar las columnas y funciones, ejecuta una vez el script `webhooks_token_usage.sql` en el SQL Editor de Supabase. Crea las columnas `tokens_*`, la función que suma tokens de forma atómica y la función de reinicio mensual.

### Cómo calcula la app

```
porcentaje = tokens_used / tokens_limit
gastado    = porcentaje × aiBudgetUsd
restante   = aiBudgetUsd − gastado
```

Los dólares son una **estimación**: asumen que `tokens_limit` equivale a tu presupuesto de IA. El **color** y el punto de bloqueo siguen el avance hacia `tokens_limit - tokens_margin`.

### Cómo definir `tokens_limit`

La forma más precisa es calibrarlo con tu gasto real. Toma lo que marca Botpress en AI Spend y los `tokens_used` que lleva el webhook:

```
precio_real_por_token = gasto_real_usd / tokens_used
tokens_limit          = presupuesto_usd / precio_real_por_token
```

Ejemplo (valores ilustrativos): si Botpress marca $0.44 y `tokens_used` es 90.000, entonces `tokens_limit ≈ 5 / (0.44 / 90.000) ≈ 1.020.000`. Deja un margen del 10 al 20% en `tokens_margin`. Si prefieres partir de precios teóricos, usa el precio de salida del modelo para el peor caso y verifica los precios vigentes con tu proveedor.

Recuerda que el crédito es **por workspace de Botpress**: si varios webhooks comparten workspace, comparten el mismo presupuesto.

## Estructura del proyecto

```
lib/
├── main.dart                         Configuración, tema y navegación (3 pestañas)
├── data.dart                         Modelos (Business, AppUser, Icc, Webhook…) y acceso a Supabase (Api)
├── widgets.dart                      Utilidades de interfaz (formDialog, confirm, AsyncList, mensajes)
└── screens/
    ├── businesses_screen.dart        Lista y CRUD de negocios
    ├── business_detail_screen.dart   Detalle del negocio: pestañas Miembros e ICC
    ├── users_screen.dart             Usuarios
    └── webhook_screen.dart           Webhooks, uso por conteo y uso de IA (tokens, %, USD)
```

## Seguridad

- Esta app **no tiene login**: cualquiera que tenga el APK o el código tiene los permisos de la clave que lleva dentro. Úsala solo tú, en tu equipo o teléfono.
- El comentario de `main.dart` indica que se necesita la clave `service_role` para saltarse RLS. Esa clave da **acceso total** a la base: nunca la subas a GitHub ni publiques la app en una tienda con ella.
- Si prefieres no usar `service_role`, deja la clave publishable y crea políticas RLS específicas para los usuarios que administren la app.
- No incluyas claves reales en el README ni en capturas de pantalla.

## Limitaciones conocidas

- `tokens_blocked` solo **avisa**: no apaga el webhook. Para que deje de recibir mensajes, el backend (`getWebhooks` / `verifyWebhook`) o el trigger de rotación de la base de datos deben saltarse los webhooks con `tokens_blocked = true`.
- Los tokens que suma el backend son una **estimación**, así que conviene calibrarlos periódicamente con el gasto real que muestra Botpress.
- Los valores permitidos de `channel` y `status` en `icc` dependen de las restricciones de tu base; la app usa `whatsapp` y `active` como valores iniciales.
- El reinicio mensual de tokens se programa con `pg_cron` (el comando está comentado en el script SQL).

## Solución de problemas

| Mensaje en la app | Causa probable |
|---|---|
| "Sin conexión con Supabase…" | Sin internet o proyecto pausado |
| "Sin permisos. Revisa la clave de Supabase…" | Faltan políticas RLS o la clave no tiene acceso a la tabla |
| "Ese registro ya existe (dato duplicado)." | Violación de una restricción única |
| "No se puede: hay datos que dependen de este registro." | Clave foránea (por ejemplo, un negocio con ICC o conversaciones) |
| La lista de webhooks no se actualiza sola | Realtime no está habilitado para la tabla `webhooks` |
| Porcentaje y dólares aparecen como `—` | `tokens_limit` está en 0; defínelo desde **Editar** |
