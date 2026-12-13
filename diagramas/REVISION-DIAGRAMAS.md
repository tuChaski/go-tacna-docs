# Revisión de diagramas — 13 de diciembre de 2026

Se revisaron las 22 fuentes existentes y se añadió navegación móvil explícita.
Se utiliza exclusivamente el contenido de develop mediante git show, aunque el
backend tenga otra rama activa. No se modificó código de los otros repositorios.

## Revisiones de referencia

- `docs`: `6164ab68836ef4514a158dabe1589b4a58c3cde2`.
- `backend`: `d3aba91874608ef49a629e5f029501a181ba2241`.
- `frontend`: `3e3d6325460f16dd828fabe7e07d03891eb36933`.
- `infraestructura`: `7439ffc6da7ac47d538a71a5757174008b54bd2d`.
- `movil`: `9edb8d939c651dd76e1c389ab46f53032e194025`.

## Fuentes de verdad

- Backend: routes/api.php, migraciones, Conductor/PosicionController y realtime/src/{server,handlers,services}.
- Infraestructura: docker-compose.yml, docker/nginx/default.conf y Dockerfile frontend.
- Móvil: src/app y servicios auth, driver y passenger de develop.
- Web: src/main.tsx y modulos/autenticacion/RutasAcceso.tsx; módulos administrativos.

## Cambios

El nombre de carpeta heredado go-tacna-location-service no identifica el servicio utilizado por Compose: se ejecuta realtime/.

- Arquitectura/contendedores: Compose, separación Nginx y gateway Laravel, puente Core–Node, recuperación por HTTP, scheduler; sin Redis operativo en este Compose.
- Las variantes v2 conservan sus rutas para enlaces históricos y muestran el mismo estado vigente; no representan sistemas alternativos activos.
- Autenticación: token y usuario, auth/me, logout y refresh Bearer disponible; sin refresh token separado inventado.
- GPS: HTTP móvil al Core, persistencia y puente firmado a Node; Socket.IO al pasajero. Se distingue el límite de primer plano de Expo Go.
- ER: asignaciones históricas, favoritos, historial, snapshots, preferencias y autorización WhatsApp.
- Navegación: Cómo llegar, Ver rutas, cuenta, favoritos, Mis viajes, perfiles y recorrido; web separada por rol.
- Casos de uso: nombres vigentes y notas de alcance; se conservan CU/RF históricos, pendientes de conciliación formal. Ocupación y publicidad no se presentan como aceptación lograda.

## Límites de esta revisión

Referencias contrastadas con GitHub. Backend se leyó desde origin/develop tras fetch; los otros cuatro develop coinciden con sus referencias remotas. Código existente no acredita despliegue ni aceptación física.
No se inició una migración de base de datos, compilación móvil o despliegue.
El backend añade proveedor peatonal HTTPS opcional, caché y máximo dos alternativas; su configuración no acredita disponibilidad externa. Las rutas de recuperación del backend no implican que exista una pantalla móvil
equivalente. Los puntos sugeridos no constituyen paraderos oficiales.

## Exportaciones

Las imágenes se generan desde las fuentes. mapa-del-sitio mantiene sus nombres
anteriores; las nuevas exportaciones usan prefijos de carpeta para evitar
colisiones. Consultar el resultado de validación antes de dar por finalizada la
revisión. No editar PNG o SVG manualmente.

## Validaci?n ejecutada

- 16 fuentes Mermaid renderizadas como SVG y PNG con Mermaid CLI 12.2.0.
- 7 fuentes PlantUML verificadas y exportadas como SVG y PNG con PlantUML.
- Se revisaron visualmente la secuencia GPS y el caso de planificaci?n/Premium.
- Los siete bloques Markdown pasaron renderización adicional.
- No se ejecutan tests m?viles por cambios exclusivamente documentales.
- No se realiz? commit, push ni despliegue.
