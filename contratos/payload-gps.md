# Esquemas de GPS y Socket.IO

Estos esquemas JSON usan Draft 7 y describen los mensajes públicos actuales. Los eventos y su autenticación se explican en [eventos-websocket.md](eventos-websocket.md). La respuesta de `POST /api/v1/tracking/position` es HTTP **202** con `{ "ok": true }`; Laravel guarda la lectura y Node emite `micro:position`.

## Solicitud GPS pública a Laravel

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["lat", "lng", "speed"],
  "additionalProperties": false,
  "properties": {
    "lat": { "type": "number", "minimum": -90, "maximum": 90 },
    "lng": { "type": "number", "minimum": -180, "maximum": 180 },
    "speed": { "type": "number", "minimum": 0 }
  }
}
```

`speed` se mide en m/s. El conductor debe iniciar el recorrido antes de enviar esta solicitud. Los endpoints de Laravel `/api/v1/conductor/posicion` y `/api/v1/tracking/position` tienen el mismo flujo, pero el primero usa `latitud`, `longitud` y `velocidad` y devuelve 201 con el recurso persistido; el segundo usa `lat`, `lng`, `speed` y devuelve 202.

## Micro publicado por Socket.IO

Es el único objeto incluido en `route:joined`, `fleet:joined` y `micro:position`. No se agregan `speedSamples`, empresa, placa ni datos personales.

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["microId", "rutaId", "lat", "lng", "speed", "status", "lastSeen"],
  "additionalProperties": false,
  "properties": {
    "microId": { "type": "integer", "minimum": 1 },
    "rutaId": { "type": "integer", "minimum": 1 },
    "lat": { "type": "number", "minimum": -90, "maximum": 90 },
    "lng": { "type": "number", "minimum": -180, "maximum": 180 },
    "speed": { "type": "number", "minimum": 0 },
    "status": { "type": "string", "enum": ["moviendo", "detenido", "desconectado"] },
    "lastSeen": { "type": "integer", "minimum": 0 }
  }
}
```

`lastSeen` es Unix en milisegundos; para una posición recuperada al iniciar Node es la fecha del GPS guardado en Laravel, no la hora del reinicio.

## Listas iniciales

`route:joined` en el namespace principal tiene exactamente `rutaId` (entero positivo) y `micros` (arreglo de objetos que cumplen el esquema **Micro** anterior). `fleet:joined` en `/admin` tiene exactamente `empresaIds` (arreglo de enteros positivos) y `micros` con el mismo esquema. Los siguientes son ejemplos de la **forma** del mensaje, con arreglo vacío válido:

```json
{ "rutaId": 3, "micros": [] }
```

```json
{ "empresaIds": [11], "micros": [] }
```

`micro:offline` lleva `{ "microId": 12, "lastSeen": 1700000000000 }`; `micro:stopped` lleva `{ "microId": 12 }`. `eta:request` lleva `{ "microId": 12, "lat": -18.0146, "lng": -70.2536 }`; la respuesta exitosa lleva `{ "microId": 12, "etaSeconds": 180, "estimated": true }`. Todos estos eventos se envían según [eventos-websocket.md](eventos-websocket.md).
