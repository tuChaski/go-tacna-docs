# Decisiones pendientes

> **Estado:** Pendiente
> **Responsable:** Royfrankly Navarro
> **Relacionado:** [README.md](README.md), [checklist.md](checklist.md), [../CONTRIBUTING.md](../CONTRIBUTING.md), [../glosario.md](../glosario.md), [../arquitectura/decisiones/](../arquitectura/decisiones/)

Decisiones que **están frenando el trabajo**. Cada una dice qué se está suponiendo hoy, qué hay que decidir, quién decide y qué se desbloquea al decidir.

Cuando se toma una decisión, se escribe el archivo en `arquitectura/decisiones/` (DEC-XXX) o se actualiza el documento que le corresponde, y esta tabla pasa a la sección de abajo.

---

## Abiertas

### 1. ¿Qué dominio y certificado se usan?

| | |
|---|---|
| **Qué está suponiendo** | El VPS de Contabo y el patrón de Nginx global → gateway local están definidos; falta elegir el dominio real de go-tacna y emitir su certificado TLS |
| **Opciones** | (a) Dominio propio, (b) Subdominio de prueba, (c) IP con certificado autofirmado |
| **Recomendación** | Hace falta HTTPS real: sin eso el Modo Conductor no funciona en un celular físico |
| **Decide** | Royfrankly |
| **Desbloquea** | Configuración del DNS, del `server_name` en el Nginx global del host y las pruebas de campo con el conductor y la app. Ver [INFRASTRUCTURE.md](../INFRASTRUCTURE.md) |

### 2. ¿El MVP incluye el panel de administración completo?

| | |
|---|---|
| **Qué está suponiendo** | El panel administra empresas, rutas, micros y conductores, pero no está claro qué entra en el MVP |
| **Opciones** | (a) Solo alta de rutas y micros en el MVP, (b) administración completa |
| **Recomendación** | (a): sin datos cargados no hay mapa que mostrar. La carga masiva puede ser un `.sql` inicial |
| **Decide** | Royfrankly y Alex |
| **Desbloquea** | El alcance del MVP y la planificación; `requisitos/` aún no existe |

---

## Cerradas

| Decisión | Resultado | Dónde quedó escrita |
|---|---|---|
| Nombre del vehículo: micro, bus o unidad | **micro**; "unidad" es el sinónimo formal en textos técnicos | [../glosario.md](../glosario.md) |
| Rol y nombres actuales del JWT | `rol` usa `admin_general` o `admin_empresa`; los claims del emisor Laravel se mantienen en snake_case | [../contratos/jwt-claims.md](../contratos/jwt-claims.md) |
| Persistencia del GPS y recuperación tras reinicio | Laravel guarda `posiciones_gps`; Node usa memoria para tiempo real y recarga la última posición de micros en recorrido al iniciar | [../arquitectura/modelo-de-datos.md](../arquitectura/modelo-de-datos.md), [../contratos/eventos-websocket.md](../contratos/eventos-websocket.md) |
| Numeración de los requerimientos | Gana la guía TF: RF-01 a RF-20, RNF-01 a RNF-07. La numeración hasta RF-45 se descarta | [../CONTRIBUTING.md](../CONTRIBUTING.md) §3 |
| Organización de las fases de planificación | Seis fases resumidas en `planificacion/README.md`; tareas y dependencias detalladas en el archivo ProjectLibre `.pod` | [../planificacion/README.md](../planificacion/README.md) |
| Flujo de Git | Gitflow simplificado, squash a `develop`, merge commit a `main`, sin ramas `release/` | [../guias/git.md](../guias/git.md) |
| Sintaxis de los diagramas | Solo Mermaid (`.mmd`), con la fuente en `diagramas/fuente/` | [../CONTRIBUTING.md](../CONTRIBUTING.md) §6 |
| Tiempo de llegada siempre estimado | El ETA se marca como estimado, nunca como hora exacta (RN-08) | [../glosario.md](../glosario.md); `requisitos/reglas-de-negocio.md` aún no existe |
| Arquitectura de 5 repositorios | Cinco repos independientes, no un monorepo. El código se migra desde `frontend/` | [README.md](README.md), [repos.md](repos.md) |
| Despliegue de aplicaciones | Compose local está configurado; hay manifiestos K3s con aplicación manual prevista, pero no se confirmó su despliegue en el VPS ni existe CD automatizado | [../CI-CD.md](../CI-CD.md), [../INFRASTRUCTURE.md](../INFRASTRUCTURE.md) |

---

## Cómo se cierra una decisión

1. Se escribe el archivo en `arquitectura/decisiones/` si es una decisión de arquitectura, o se actualiza el documento que corresponda si es de contenido. La plantilla `plantillas/decision.md` aún no existe.
2. Se mueve la fila de **Abiertas** a **Cerradas** con un enlace al archivo.
3. Se actualiza el documento afectado: glosario, contratos, planificacion o el que sea.
4. Se avisa en el Pull Request a quien tenga pendiente trabajar con la decisión.
