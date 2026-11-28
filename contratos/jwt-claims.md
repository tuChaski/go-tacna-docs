# Claims del JWT

> **Estado:** Alineado con Backend Core y el servicio de tiempo real
> **Responsables:** Royfrankly y David Montoya
> **Relacionado:** [eventos-websocket.md](eventos-websocket.md), [openapi.yaml](openapi.yaml)

## Emisión y uso

`POST /api/v1/auth/login` entrega un JWT firmado con el `JWT_SECRET` compartido por Laravel y Node. El cliente lo envía como `Authorization: Bearer <token>`. El servidor Node acepta los claims actuales en `snake_case` y conserva compatibilidad con los nombres anteriores en `camelCase` (`role`, `microId`, `rutaId`).

## Claims actuales de Laravel

| Claim | Tipo | Uso |
| --- | --- | --- |
| `sub` | ID del usuario | Identidad estándar de JWTAuth |
| `rol` | string | `pasajero`, `conductor`, `admin_general` o `admin_empresa` |
| `nombre`, `apellido`, `correo` | string | Datos del usuario |
| `micro_id` | integer o null | Micro asignado al conductor cuando se emite el token |
| `ruta_id` | integer o null | Ruta del micro asignado |
| `empresa_ids` | array de integer | Empresas del `admin_empresa`; vacío para los demás roles |
| `iss`, `iat`, `exp`, `nbf`, `jti` | estándar JWTAuth | Emisor, emisión, expiración, vigencia e identificador del token |

`micro_id` y `ruta_id` pueden quedar desactualizados después de una reasignación. Laravel consulta la asignación vigente antes de aceptar GPS y Node revalida un token de conductor recibido directamente contra `GET /api/v1/conductor/asignacion-actual` en Laravel. Node nunca confía solo en los ID del JWT para decidir el micro o la empresa.

Cuando Laravel reenvía `start`, `position` o `stop` a Node, usa una credencial **interna** firmada con `realtime_bridge: true`, `realtime_action`, `realtime_bridge_at` y `empresa_id`. Node verifica firma, expiración, acción y una ventana máxima de 10 s; así evita una consulta circular de vuelta a Laravel durante la transacción. Estos claims internos no forman parte del token que debe construir un cliente. Laravel persiste el GPS y el cambio de estado, y Node lo difunde por Socket.IO; si la sincronización falla, Laravel responde 503 y revierte la operación.

El endpoint público del conductor es `/api/v1/tracking/position`; el endpoint `/tracking/position` de Node es interno en la configuración Docker. El pasajero se conecta a Socket.IO sin JWT en el handshake y se une a una sala mediante `route:join`. El administrador se conecta al namespace `/admin` con `auth: { token: JWT }`; Node consulta `GET /api/v1/admin/tiempo-real/acceso` y revalida el acceso cada 5 s. Ver [eventos-websocket.md](eventos-websocket.md).

No se emiten actualmente los claims `empresaId`, `conductorPerfilId`, `administradorPerfilId` ni `suscripcionId` de una propuesta anterior. Las comprobaciones de empresa, perfil y suscripción se realizan contra los datos actuales del Backend Core donde corresponda. Cambiar los claims públicos requiere actualizar este contrato, los emisores y los consumidores de JWT juntos.
