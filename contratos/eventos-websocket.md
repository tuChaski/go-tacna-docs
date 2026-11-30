# Eventos Socket.IO

> Estado: implementación actual del backend. Ver también [REST](openapi.yaml), [JWT](jwt-claims.md) y [esquemas GPS](payload-gps.md).

La URL local con Docker es `http://localhost:8001` y el path es `/socket.io/`. Socket.IO admite WebSocket y polling. El puerto `3001` queda dentro de la red Docker. El conductor envía GPS al endpoint REST de Laravel; Laravel lo persiste y lo reenvía a Node con una credencial interna temporal.

## Pasajero: namespace principal `/`

La conexión y `route:join` admiten invitados. `rutaId` debe ser un entero positivo. Para recibir el permiso Premium, el pasajero conecta con `auth: { token: JWT }`; Node consulta `GET /api/v1/pasajero/tiempo-real/acceso` y vuelve a validar el permiso cada 5 s. Un invitado, token inválido, plan vencido o cancelado y una cuenta sin Premium vigente reciben el límite gratuito de **dos micros por ruta**. Ante un fallo de verificación, Node aplica ese límite.

| Dirección | Evento | Carga | Resultado |
| --- | --- | --- | --- |
| Cliente → servidor | `route:join` | `rutaId` como número, por ejemplo `3` | Recibe `route:joined` con los micros autorizados. |
| Cliente → servidor | `route:leave` | `rutaId` como número | Deja de seguir la ruta; no hay confirmación. |
| Cliente → servidor | `eta:request` | `{ "microId": 12, "lat": -18.0146, "lng": -70.2536 }` | Respuesta por callback o `eta:response`. |
| Servidor → cliente | `route:joined` | `{ "rutaId": 3, "micros": [Micro] }` | Lista completa de los micros autorizados. Se repite si cambia la selección o el permiso. El cliente debe reemplazar la lista anterior de esa ruta. |
| Servidor → cliente | `micro:position` | `Micro` | Nueva posición de un micro autorizado. |
| Servidor → cliente | `micro:offline` | `{ "microId": 12, "lastSeen": 1700000000000 }` | Más de 120 s sin GPS de un micro autorizado. |
| Servidor → cliente | `micro:stopped` | `{ "microId": 12 }` | Recorrido finalizado de un micro autorizado. |
| Servidor → cliente | `error` | `{ "message": "rutaId inválido" }` | Validación o límite de eventos. |

`Micro` tiene **solo** `microId`, `rutaId`, `lat`, `lng`, `speed`, `status` y `lastSeen`. Los ID son enteros positivos; `speed` está en m/s; `lastSeen` es Unix en milisegundos. `status` vale `moviendo`, `desconectado` o `detenido`. `speedSamples`, `empresaId`, datos del conductor y otros campos internos nunca aparecen en este DTO. `route:joined` omite micros detenidos.

El nivel gratuito conserva los micros que ya sigue mientras estén activos y completa los espacios disponibles por `microId` ascendente. Si uno termina, `micro:stopped` va seguido de un nuevo `route:joined` con su reemplazo. Premium recibe todos los micros activos. Al reconectar se calcula de nuevo la selección; al vencer o cancelar Premium, un nuevo `route:joined` reduce la lista a dos. `eta:request` solo admite micros que la conexión sigue en ese momento.

`eta:request` valida micro y coordenadas. Con callback, Node responde `callback(null, { microId, etaSeconds, estimated: true })` o `callback({ error: "..." })`. Sin callback emite `eta:response` con el objeto de éxito o error. ETA usa distancia en línea recta y velocidad media en memoria, con mínimo de 2 m/s; es una **estimación**, no considera trazado, tráfico ni paraderos. El límite es 60 eventos por minuto y conexión para `route:join`, `route:leave` y `eta:request` en conjunto.

## Administración: namespace `/admin`

El cliente conecta a `/admin` con `auth: { token: JWT }`. Node consulta `GET /api/v1/admin/tiempo-real/acceso` de Laravel y acepta solo `admin_general` o `admin_empresa` con empresas activas autorizadas. Las salas `empresa:{id}` se asignan en el servidor; el cliente no las elige.

| Evento recibido | Carga | Uso |
| --- | --- | --- |
| `fleet:joined` | `{ "empresaIds": [11], "micros": [Micro] }` | Lista inicial de micros autorizados. Se repite si cambia el alcance de empresas. |
| `micro:position` | `Micro` | GPS nuevo de una empresa autorizada. |
| `micro:offline` | `{ "microId": 12, "lastSeen": 1700000000000 }` | Micro sin GPS reciente. |
| `micro:stopped` | `{ "microId": 12 }` | Recorrido finalizado. |
| `admin:revoked` | `{ "message": "..." }` | Sesión caducada, acceso revocado o fallo de revalidación; Node desconecta al cliente. |

Node vuelve a validar la autorización cada 5 s por defecto. Las listas y eventos de `/admin` usan el mismo DTO público `Micro`, sin datos personales del conductor. Para consultar datos administrativos adicionales se usa la API REST con JWT y alcance por empresa.

## Arranque, recuperación y frescura

Antes de aceptar conexiones, Node consulta todas las páginas de `GET /api/v1/micros/activos` en Laravel. Recupera solo micros con `estado: en_recorrido`, ruta y empresa activas y `ultima_posicion` válida. Conserva la fecha real del GPS: si supera `OFFLINE_AFTER_MS` (120 000 ms por defecto), aparece como `desconectado`; no se presenta como posición fresca. Micros disponibles, detenidos o sin GPS no entran en la lista. Una carga tardía no reemplaza un GPS nuevo ni reactiva un recorrido detenido.

Si Laravel no responde, Node reintenta cada 5 s y espera la recuperación antes de aceptar sockets. El log `Posiciones GPS recuperadas: N` confirma el arranque; `N=0` también es válido cuando no hay recorridos con GPS guardado. Tras arrancar, un temporizador revisa cada 15 s el estado offline.

## Comprobación local

Desde el repositorio de infraestructura:

```bash
sudo docker compose up -d --wait
sudo docker compose logs --tail=30 websocket
curl 'http://localhost:8001/socket.io/?EIO=4&transport=polling'
```

El handshake debe empezar por `0{`. La recuperación con datos reales se comprueba iniciando un recorrido, enviando GPS, reiniciando `websocket` y leyendo `route:joined` o `fleet:joined` al conectar de nuevo.
