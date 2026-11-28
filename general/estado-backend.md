# Estado del backend y trabajo pendiente

> Corte: 28 de noviembre de 2026. Basado en las rutas, migraciones, handlers y pruebas del repositorio `rutas-en-tiempo-real-backend`, rama `feature/tracking-fases-2-4`. Los cambios de esa rama deben integrarse en `develop` para que el equipo los reciba desde allí.

## Implementado en la rama indicada

| Área | Comportamiento actual |
| --- | --- |
| Docker local | PostgreSQL/PostGIS, Laravel Core, gateway, Node/Socket.IO, frontend y Nginx en Compose. El móvil se ejecuta aparte con Expo. |
| Autenticación y alcance | JWT; roles `pasajero`, `conductor`, `admin_general`, `admin_empresa`; listas administrativas limitadas a empresas autorizadas. |
| Rutas y micros | Consultas públicas, filtros y paginación; el DTO público de micro omite datos personales del conductor. |
| Asignaciones | `conductores_micro` conserva fecha de inicio/fin; consulta por micro y por el conductor autenticado. Las fechas importadas de asignaciones antiguas se marcan estimadas. |
| Pasajero | Favoritos de ruta o micro; historial de viajes propio con origen, destino y fechas opcionales; endpoints de gestión protegidos por propiedad. |
| Conductor y GPS | Iniciar, reportar y finalizar recorrido; Laravel valida asignación vigente, persiste GPS en `posiciones_gps` y sincroniza Node. Si Node falla, responde 503 y revierte la operación. |
| Tiempo real | Salas públicas por ruta y namespace `/admin` por empresa; DTO `Micro` sin campos internos; revalidación administrativa periódica; ETA estimado; eventos de posición, desconexión y finalización. |
| Reinicio de Node | Recupera desde Laravel la última posición de micros que continúan en recorrido antes de aceptar sockets. Las posiciones viejas aparecen desconectadas. |
| Operaciones antiguas del contrato | Se retiraron las rutas inexistentes de OpenAPI y se documentaron las rutas reales para micros de una ruta, asignación de conductor, posiciones GPS y suscripciones propias. |

### Sustituciones de rutas antiguas

| Ruta retirada del contrato | Ruta que ofrece Laravel |
| --- | --- |
| `GET /rutas/{id}/micros` | `GET /rutas/{id}` incluye `data.micros`; para la lista viva usa Socket.IO `route:join`. |
| `PATCH /micros/{id}/conductor` | `PATCH /micros/{id}` con `conductor_actual_id`; las fechas se consultan en `GET /micros/{id}/asignaciones`. |
| `GET /micros/{id}/posiciones` | `GET /posiciones?micro_id={id}` con JWT administrativo; admite filtros `desde` y `hasta`. |
| `GET /suscripciones/me` | `GET /mis-suscripciones` lista todas las suscripciones propias; el detalle es `GET /mis-suscripciones/{id}`. |

## Evidencia y límites de las pruebas

- Laravel: el usuario ejecutó `php artisan test --compact` con **69 pruebas y 287 aserciones aprobadas** tras las fases previas. Esa cifra corresponde a ese momento, no a un despliegue futuro.
- Node: **11 pruebas aprobadas**; la prueba opcional que usa Docker real se omite en la suite normal. La integración local probó recuperación, paginación, listas por ruta/empresa y DTO público.
- En Docker local, `/socket.io/` respondió 200 y el log mostró `Posiciones GPS recuperadas: 0` seguido de `Realtime server on port 3001`. Esto confirma que Node pudo consultar Laravel y arrancar, **no** prueba la recuperación con una posición real guardada.

## Pendiente de comprobar o decidir

1. **Circuito real tras reinicio:** con un micro en recorrido, enviar GPS, reiniciar `websocket` y verificar `route:joined` y `fleet:joined` con ese micro, su `lastSeen` real y el alcance correcto de la empresa. Repetir con GPS antiguo para comprobar `desconectado`.
2. **Integración de clientes:** web y móvil deben consumir el contrato actual de [Socket.IO](../contratos/eventos-websocket.md) y los endpoints nuevos. No se da por terminada su interfaz por tener listo el backend.
3. **Paraderos e ida/vuelta:** no existen tablas ni endpoints oficiales. **No bloquean** el seguimiento GPS, la selección de puntos libres ni el circuito actual del MVP. Añadirlos requiere una decisión de producto y cambios coordinados de datos, API y clientes; no se deben inventar paraderos o trazados inversos.
4. **Despliegue compartido:** la rama de backend y los cambios de infraestructura deben quedar publicados e integrados en `develop`. Cada compañero crea su propio `.env` de infraestructura y arranca Compose; los volúmenes de base de datos no se comparten por Git.

## Referencias de uso

- [Contrato REST](../contratos/openapi.yaml), [eventos Socket.IO](../contratos/eventos-websocket.md), [claims JWT](../contratos/jwt-claims.md) y [modelo de datos](../arquitectura/modelo-de-datos.md).
- [README de infraestructura](../../rutas-en-tiempo-real-infraestructura/README.md) para el arranque con Docker.
