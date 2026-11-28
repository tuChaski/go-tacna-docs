# Modelo de datos implementado

> Fuente: migraciones del repositorio `rutas-en-tiempo-real-backend/gotacna-backend-core/database/migrations/` al 28 de noviembre de 2026. Este resumen describe el esquema del código; cada entorno debe ejecutar sus migraciones.

| Tabla | Datos y relaciones principales |
| --- | --- |
| `usuarios` | DNI, nombre, apellido, correo, teléfono, contraseña, rol y estado activo. Roles: pasajero, conductor, admin general o admin de empresa. |
| `empresas` | Empresa operadora; tiene rutas, micros y perfiles. |
| `administrador_empresa_perfiles` | Perfil asociado a usuario y empresa. |
| `conductor_perfiles` | Perfil único por usuario, asociado a empresa; contiene licencia y estado operativo. |
| `rutas` | Pertenece a empresa; `nombre_ruta`, `activo` y un único `trazado_ruta`. En PostgreSQL es `geometry(LineString, 4326)` con índice GiST; en pruebas SQLite se usa JSON. |
| `micros` | Pertenece a empresa, ruta opcional y conductor actual opcional; placa única, capacidad y estado. El conductor actual no puede estar asignado a dos micros. |
| `posiciones_gps` | Pertenece a micro; latitud, longitud, velocidad y `fecha_hora`. Índice por micro y fecha. |
| `conductores_micro` | Historial de asignaciones conductor–micro con `fecha_inicio`, `fecha_fin` y marca de inicio estimado para asignaciones anteriores a la migración. Una asignación abierta por micro y por conductor. |
| `planes`, `suscripciones` | Catálogo y suscripciones de pasajeros. |
| `favoritos` | Pertenece a usuario; referencia una ruta **o** un micro, con unicidad por usuario y destino. |
| `historial_recorridos` | Viajes registrados por cada pasajero; ruta, micro opcional, origen/destino opcionales y fechas de inicio/fin. No es un registro automático de cada posición del bus. |

Las tablas base de Laravel para caché y trabajos también se migran. **No hay tablas de paraderos ni de sentidos ida/vuelta.** El sistema permite seguir la ruta existente sin exigir paraderos oficiales; incorporar paraderos o trazados separados sería una decisión de producto y requeriría contrato, API y migraciones adicionales.

Laravel persiste cada GPS aceptado en `posiciones_gps`. Node conserva el estado en vivo y las muestras para ETA en memoria, y al reiniciar recupera la última posición de los micros que siguen en recorrido desde la API de Laravel. Una posición antigua se marca como desconectada. La recuperación no reemplaza el historial GPS persistido ni agrega una tabla nueva.
