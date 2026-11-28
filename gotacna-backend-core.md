# Guía de contexto: gotacna-backend-core

> **Propósito:** orientar cambios en la API y la lógica central del dominio de Go-Tacna.

## Ubicación y responsabilidad

- Repositorio: `go-tacna-backend`
- Componente: `gotacna-backend-core/`
- Stack previsto: Laravel 13 / PHP 8.3+.
- Responsabilidad: API REST, autenticación JWT, autorización por roles, validación y operaciones de negocio para cuentas, empresas, rutas, micros, conductores y datos relacionados.
- Persistencia prevista: PostgreSQL 16 + PostGIS. La base es un servicio separado; sus secretos y parámetros de conexión vienen del entorno.

Este componente contiene las reglas del dominio y no es el proxy de entrada ni el servicio de WebSocket. Mantén las responsabilidades separadas al agregar rutas o lógica.

## Estado actual de la rama de backend

La rama `feature/tracking-fases-2-4` contiene autenticación, administración por empresa, rutas, micros, conductor, persistencia GPS, asignaciones con fechas, favoritos e historial de viajes del pasajero. `rutas.trazado_ruta` es `geometry(LineString, 4326)` en PostgreSQL; `posiciones_gps` guarda coordenadas y fecha. El esquema y las relaciones están en [modelo de datos](arquitectura/modelo-de-datos.md).

El conductor inicia con `POST /api/v1/conductor/iniciar`, envía GPS mediante `POST /api/v1/tracking/position` (202) o `POST /api/v1/conductor/posicion` (201), y finaliza con `POST /api/v1/tracking/stop` o `POST /api/v1/conductor/finalizar`. Laravel valida la asignación vigente, guarda GPS y notifica a Node. Si Node falla, devuelve 503 y revierte la operación.

Los administradores consultan asignaciones fechadas en `GET /api/v1/micros/{id}/asignaciones`; el conductor consulta las suyas en `GET /api/v1/conductor/asignaciones`. Favoritos e historial propios usan `/api/v1/mis-favoritos` y `/api/v1/mi-historial`. Los endpoints de verificación interna para Node son `GET /api/v1/conductor/asignacion-actual` y `GET /api/v1/admin/tiempo-real/acceso`.

El usuario ejecutó la suite Laravel con 69 pruebas y 287 aserciones aprobadas tras la implementación. Esto no sustituye la prueba real de recuperación de GPS después de reiniciar Node; ver [estado y pendientes](general/estado-backend.md).

## Contratos compartidos

- Contrato REST: [`contratos/openapi.yaml`](contratos/openapi.yaml).
- Claims del token: [`contratos/jwt-claims.md`](contratos/jwt-claims.md).
- Eventos compartidos con tiempo real: [`contratos/eventos-websocket.md`](contratos/eventos-websocket.md).
- Modelo de datos: [`arquitectura/modelo-de-datos.md`](arquitectura/modelo-de-datos.md).

No cambies nombres de campos, rutas públicas ni claims de forma aislada: actualiza primero el contrato compartido y coordina los clientes y Location Service que lo consumen.

## Flujo de trabajo para cambios

1. Lee el README, `composer.json`, las rutas, modelos, migraciones, servicios y pruebas actuales del componente.
2. Comprueba si el comportamiento ya existe y respeta las convenciones del Laravel instalado.
3. Para cambios de esquema, considera tanto migraciones como compatibilidad de datos existentes.
4. Usa las herramientas y scripts definidos por `composer.json` para instalar, probar y validar; no asumas versiones adicionales.
5. No guardes credenciales, tokens ni archivos `.env` en Git.

Los detalles de implementación y comandos son los del código actual. Esta guía da contexto y no reemplaza el README ni las pruebas.
