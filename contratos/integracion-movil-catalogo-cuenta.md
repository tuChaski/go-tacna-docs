# Integración móvil: catálogo y Mi cuenta

Base: `/api/v1`. Las respuestas individuales usan `{ "success": true, "data": ... }`. Los errores de validación usan HTTP 422; sin JWT, HTTP 401. Los endpoints públicos solo muestran rutas activas de empresas activas.

| Operación | Autenticación | Respuesta |
| --- | --- | --- |
| `GET /rutas/catalogo` | Opcional | `200`, `data: [{id, nombre_corto}]`. No hay trazados ni micros. |
| `GET /rutas/{id}/basica` | Opcional | `200`, `data: {id, empresa_id, nombre_ruta, activo}`; `404` si no es visible. |
| `GET /rutas/{id}/trazado` | Opcional | `200`, `data: {id, trazado_ruta}`. `trazado_ruta` es GeoJSON `LineString`; `404` si no es visible. |
| `PATCH /auth/me` | Bearer JWT | `200`, `data` con el usuario actualizado; `422` para campos prohibidos o correo duplicado. |
| `POST /auth/password/change` | Bearer JWT | `200`, mensaje y JWT actual invalidado; `422` para contraseña actual incorrecta o datos inválidos. |
| `GET /mis-favoritos` | Bearer JWT de pasajero | `200`, lista paginada. La ruta anidada contiene solo `id`, `empresa_id`, `nombre_ruta` y `activo`. |

`GET /rutas` y `GET /rutas/{id}` conservan su respuesta anterior, que incluye trazado. Para el mapa con varias rutas, el cliente puede pedir el catálogo una vez y los trazados seleccionados con solicitudes independientes. El seguimiento Socket.IO permanece separado y conserva el límite de micros por ruta. Al quitar una línea, emitir `route:leave`.

Ejemplos:

```http
GET /api/v1/rutas/catalogo

HTTP/1.1 200 OK
{"success":true,"data":[{"id":1,"nombre_corto":"Ruta 101"}]}
```

```http
GET /api/v1/rutas/1/trazado

HTTP/1.1 200 OK
{"success":true,"data":{"id":1,"trazado_ruta":{"type":"LineString","coordinates":[[-70.25,-18.01],[-70.24,-18.02]]}}}
```

```http
PATCH /api/v1/auth/me
Authorization: Bearer <JWT>
Content-Type: application/json

{"nombre":"Ana","telefono":"999111222"}
```

Se pueden editar `nombre`, `apellido`, `correo` y `telefono`; todos son opcionales, pero los enviados deben ser válidos. `id`, `dni`, `rol`, `activo`, `plan`, `plan_id` y contraseñas están prohibidos en esta operación. El correo cambiado se aplica inmediatamente; aún no existe un flujo de verificación de correo o celular. El JWT existente puede conservar claims antiguos hasta renovarlo, aunque la respuesta del endpoint contiene el perfil actualizado.

```http
POST /api/v1/auth/password/change
Authorization: Bearer <JWT>
Content-Type: application/json

{"password_actual":"anterior123","password":"nueva12345","password_confirmation":"nueva12345"}
```

Después del `200`, borrar el JWT guardado en el móvil y mostrar el inicio de sesión. La invalidación afecta al token de esa solicitud; otros tokens ya emitidos siguen sujetos a su vencimiento actual.

Ejemplo TypeScript para cargar trazados elegidos sin mezclar respuestas:

```ts
const ids = [1, 2, 3];
const trazados = await Promise.all(ids.map(async id => {
  const response = await fetch(`${apiBase}/rutas/${id}/trazado`);
  if (!response.ok) throw new Error(`Ruta ${id}: ${response.status}`);
  return (await response.json()).data as { id: number; trazado_ruta: { type: 'LineString'; coordinates: number[][] } };
}));
```

La lista de favoritos conserva paginación. Tras `POST /mis-favoritos`, el cliente puede incorporar `data` localmente; tras `DELETE`, puede retirar el ID localmente sin repetir `GET /mis-favoritos`.
