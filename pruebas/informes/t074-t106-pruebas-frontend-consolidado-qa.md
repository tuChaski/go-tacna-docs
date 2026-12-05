# T074 y T106 — Pruebas del frontend web y consolidado general de calidad (QA)

> **Estado:** Actualizado (en seguimiento activo)
> **Responsable:** Edison Catari
> **Última actualización:** 2026-12-05
> **Relacionado:** [plan-de-pruebas.md](../plan-de-pruebas.md), [matriz-de-trazabilidad.md](../matriz-de-trazabilidad.md), [t054-pruebas-usabilidad-figma.md](t054-pruebas-usabilidad-figma.md), [t095-hallazgos-usabilidad.md](t095-hallazgos-usabilidad.md), [t070-t076-ejecucion-pruebas-backend-seguridad.md](t070-t076-ejecucion-pruebas-backend-seguridad.md)

## 1. Ejecución de pruebas sobre `go-tacna-frontend` (`T074` — `PRB-043`)

Se evaluó la aplicación web desplegada en `https://www.go-tacna.site` y el código fuente actualizado en la rama `develop` de `go-tacna-frontend` (`3e3d632`, tras la integración de `PR #131`, `PR #132`, `PR #134` [`T058`] y `PR #135` [`T060`]), cubriendo pruebas unitarias, compilación de producción, pruebas E2E automatizadas con Playwright, tiempos de carga de rutas SPA y accesibilidad:

### 1.1. Pruebas unitarias, análisis estático y empaquetado de producción
- **Suite unitaria completa (`node --test pruebas/*.test.mjs`):** **`177 / 177` pruebas aprobadas (`0 fail`, `0 skipped`) en `875.4 ms`**, cubriendo autenticación, sesión HTTP, geometría de rutas, consulta pública (`T057` / `PR #132`), visor de mapa (`T058` / `PR #134`), seguimiento de flota y tiempo real (`T060` / `PR #135`) e identidad pública.
- **Scripts de integración (`pruebas/integracion-crud.mjs`, `pruebas/integracion-seguimiento.mjs`, `pruebas/integracion-t060-completa.mjs`):** Verifican flujos CRUD, restricciones de rol/alcance (`403`/`422`), conflictos de negocio (`409`) y seguimiento/monitoreo.
- **Compilación de producción (`npm run build` — `tsc -b && vite build`):** `2124` módulos transformados sin errores de tipos en **`2.01 s`** (incluyendo `maplibre-gl` y `MapaBuses3D` cargado de forma diferida).

| Artefacto generado (`dist/`) | Tamaño minificado | Tamaño comprimido (`gzip`) | Observación QA |
|---|---|---|---|
| `dist/index.html` | `0.77 kB` | `0.43 kB` | Punto de entrada SPA con contenedor `id="root"`. |
| `dist/assets/RutasAcceso-*.css` | `39.68 kB` | `11.61 kB` | Estilos de acceso y panel administrativo. |
| `dist/assets/index-*.css` | `115.35 kB` | `20.84 kB` | Estilos base Tailwind CSS v4 y vistas públicas/seguimiento (`T057`, `T058`, `T060`). |
| `dist/assets/RutasAcceso-*.js` | `255.80 kB` | `77.76 kB` | Módulo de autenticación y administración separado por ruta. |
| `dist/assets/index-*.js` | `383.03 kB` | `123.08 kB` | Núcleo React, enrutador, landing principal y consulta pública. |
| `dist/assets/MapaBuses3D-*.js` | `554.85 kB` | `139.18 kB` | Cargado de forma diferida (`React.lazy` en `MapaPublico.tsx`); supera los `500 kB` por incluir `three`. |
| `dist/assets/maplibre-gl-*.js` | `1,102.08 kB` | `302.17 kB` | Motor cartográfico vectorial integrado en el visor de mapa. |

### 1.2. Verificación en vivo de rutas SPA, responsividad y accesibilidad (`https://www.go-tacna.site`)

| Ruta evaluada en producción | Estado HTTP | Latencia medida | Criterio verificado (`PRB-043`) |
|---|---|---|---|
| `/` (Landing pública e inicio) | `HTTP 200` | `1045 ms` (1.ª carga TLS) | Renderiza navegación, hero, mapa de unidades y catálogo de rutas públicas (`RF-04`, `RF-05`). |
| `/mapa` (Visor público 3D) | `HTTP 200` | `210 ms` | Carga diferida (`Suspense`) de `MapaBuses3D`, diseño adaptable (`min-h-[60svh]`, `lg:grid-cols-[minmax(0,1fr)_320px]`) y atributos ARIA (`aria-label`, `role="status"`). |
| `/login` y `/registro` | `HTTP 200` | `206 ms` / `206 ms` | Formularios de inicio de sesión y alta de pasajero conectados a `/api/v1/auth/*` (`RF-01`, `RF-02`). |
| `/admin`, `/admin/empresas`, `/admin/rutas`, `/admin/micros`, `/admin/conductores` | `HTTP 200` | `205 ms` a `212 ms` | Enrutamiento SPA de Nginx (`try_files`) operativo sin errores `404` al recargar subrutas administrativas (`RF-15`, `RF-16`). |

### 1.3. Auditoría E2E automatizada con Playwright y gestión de hallazgos (`PR #131`)

Se ejecutó una suite automatizada E2E en Chromium (`tests/e2e/auth.spec.ts` y `tests/e2e/admin-empresa.spec.ts`, en modo solo lectura contra la API desplegada) cubriendo **9 casos de prueba** (`TC-AUTH-01`..`02`, `TC-REG-01`..`05` y `TC-ADMIN-01`..`02`). Tras aplicar las correcciones en `tuChaski/go-tacna-frontend#131` (commit `adf1cf7`, fusionado en `develop` en `24b8a86` y conservado tras `3e3d632`), la ejecución cerró con **`9 / 9` casos aprobados (`38.5 s`)**, **`0` errores de consola JS** y **`0` excepciones de página**.

**Hallazgos corregidos y verificados en Frontend (`go-tacna-frontend#131`):**

| ID | Severidad | Hallazgo detectado | Corrección aplicada y verificada | Estado |
|---|---|---|---|---|
| `QA-01` | Alta | `/registro` y formularios administrativos no validaban formato estricto de DNI ni teléfono celular peruano antes del envío. | Reglas `^\d{8}$` (`maxLength={8}`, `inputMode="numeric"`) y `^9\d{8}$` (`maxLength={9}`, `inputMode="tel"`) con alertas locales en `formulario-acceso.ts` y `FormularioRegistro.tsx`. | **Cerrado (`PR #131`)** |
| `QA-02` | Alta | Excepción `TypeError: Cannot read properties of undefined (reading '_leaflet_pos')` al abandonar el detalle de ruta durante la animación de `fitBounds`. | Desactivación de animación en `fitBounds` y limpieza de animaciones en el desmontaje de `MapaRuta.tsx` (`TC-ADMIN-02`: 6 navegaciones, 0 excepciones). | **Cerrado (`PR #131`)** |
| `QA-03` | Media | Botón **Eliminar** permanecía habilitado en registros con dependencias activas y los mensajes de negocio `409` no se mostraban al usuario. | Deshabilitación preventiva con `title` explicativo en conductores con micro asignado, micros `en_recorrido` y rutas con `micros_count > 0`; visualización de placa asignada en Conductores y exposición del `message` en `409 Conflict`. | **Cerrado (`PR #131`)** |
| `QA-05` | Media | Los mensajes de error de validación local en formularios de acceso carecían de rol accesible para lectores de pantalla. | Incorporación de `role="alert"` en alertas de validación de `InicioSesion.tsx`, verificado en `TC-REG-01`..`03`. | **Cerrado (`PR #131`)** |
| `QA-07` | Baja | Textos de aviso huérfanos en vistas de detalle tras la reorganización del panel en `PR #128`. | Retiro de avisos redundantes y restricción de la ayuda de edición del mapa únicamente al modo editable (`Avisos detalle: []`). | **Cerrado (`PR #131`)** |
| `QA-08` | Baja | Campos del formulario `/registro` sin atributos `name` ni `placeholder` consistentes. | Normalización de `name` y `placeholder` en los 7 campos de `/registro`, verificado en `TC-REG-05`. | **Cerrado (`PR #131`)** |

**Hallazgos derivados en Backend (`go-tacna-backend` — verificados sobre `develop` en `6e8ea16` tras `PR #11` y `PR #12`):**

| ID | Severidad | Descripción en servidor y estado tras `PR #11` y `PR #12` | Issue en GitHub | Estado |
|---|---|---|---|---|
| `QA-01` (Backend) | Alta | Exigir validación estricta de formato DNI (`^\d{8}$`) y teléfono (`^9\d{8}$`) en `RegisterRequest`, `ConductorPerfilRequest`, `UsuarioRequest` y `MicroRequest` (sin cambios en `6e8ea16`). | [go-tacna-backend#5](https://github.com/tuChaski/go-tacna-backend/issues/5) | **Abierto** |
| `QA-04` (Backend) | Media | Exponer `micros_count` (`withCount('micros')`) y soportar filtro `activo=0` en `RutaController::index()` para habilitar el bloqueo preventivo de eliminación en rutas con flota (sin cambios en `6e8ea16`). | [go-tacna-backend#6](https://github.com/tuChaski/go-tacna-backend/issues/6) | **Abierto** |
| `QA-06` (Backend) | Alta | `DELETE` de micros y rutas ya devuelven `HTTP 409` ante asignaciones o historial (`PR #11`); resta restringir `PATCH /api/v1/empresas/{empresa}/estado` exclusivamente a `admin_general` (`HTTP 403`) en `routes/api.php`. | [go-tacna-backend#7](https://github.com/tuChaski/go-tacna-backend/issues/7) | **Abierto (avance parcial)** |

---

## 2. Consolidado general de resultados de pruebas (`T106`)

A la fecha de corte (`2026-12-05`), el aseguramiento de calidad registra **362 pruebas automatizadas de código en verde (`0` fallos)** (`62` base backend Core/Gateway + `12/13` realtime Node.js + `177` unitarias frontend + `9` E2E Playwright + `32` smoke móvil + `70` UI Jest móvil en `14/14` suites sobre `b8ec5d8`, sin contar las suites PHPUnit adicionales incorporadas en `PR #11` y `PR #12`), además de **25 casos de usabilidad evaluados sobre prototipo**, **27 comprobaciones HTTP/RBAC/SPA** y **validación parcial en dispositivo físico Android (`Samsung SM-A556E`, Android 16) con APK firmado (`pe.gotacna.movil` v1.0.0, `versionCode: 2`)**:

| Fase del Plan de Pruebas | Tareas cubiertas | Evidencia documental en `pruebas/` | Cobertura alcanzada | Estado de la fase |
|---|---|---|---|---|
| **Planificación y trazabilidad QA** | `T069` | [plan-de-pruebas.md](../plan-de-pruebas.md), [matriz-de-trazabilidad.md](../matriz-de-trazabilidad.md) | `RF-01` a `RF-20`, `RNF-01` a `RNF-07` y `DEC-001` a `DEC-003` vinculados a `PRB-001`..`PRB-045` | **Completada y en actualización continua (`PR #22`, `PR #29`)** |
| **Usabilidad en prototipo e interfaz UI** | `T054`, `T095` | [t054-pruebas-usabilidad-figma.md](t054-pruebas-usabilidad-figma.md), [t095-hallazgos-usabilidad.md](t095-hallazgos-usabilidad.md) | `25` casos (`PRB-001` a `PRB-025`); regla de **3 toques** cumplida en los 6 escenarios de pasajero; `6` hallazgos (`HLZ-001` a `HLZ-006`) documentados | **Completada (`PR #20`, `PR #23`)** |
| **Pruebas unitarias, API REST y WebSocket** | `T099`, `T070`, `T071` | [t070-t076-ejecucion-pruebas-backend-seguridad.md](t070-t076-ejecucion-pruebas-backend-seguridad.md), `realtime/test/*.js` y `go-tacna-backend#4`, `#11`, `#12` | `62` pruebas base Core/Gateway (más suites `PasswordRecoveryTest` y `PassengerAccessTest` en `6e8ea16`) + **`12/13` pass (`1` skip Docker)** en Realtime Node.js (`6e8ea16`), incluyendo ETA Haversine (`PRB-031`), offline 120 s (`T041`), rate limit (`T097`) y seguimiento gratuito/Premium (`T034`) | **Ejecutada (`PR #4`, `PR #11`, `PR #12` en backend); 3 issues QA abiertos (`#5`, `#6`, `#7`)** |
| **Integración, carga, seguridad y ramas** | `T072`, `T075`, `T076`, `T077` | [t070-t076-ejecucion-pruebas-backend-seguridad.md](t070-t076-ejecucion-pruebas-backend-seguridad.md) | `18` sondas en vivo (TLS/301, JWT 4 roles, RBAC `401`/`403`/`415`/`422`, ráfaga `10/10` en `989 ms` promedio) + fix JWT `HLZ-INT-001`, `409` en `DELETE` (`PR #11`) y contratos alineados (`PR #31`) | **Ejecutada; seguimiento de `PATCH /empresas/{id}/estado` en `go-tacna-backend#7`** |
| **Pruebas de plataforma web (`go-tacna-frontend`)** | `T074` | Presente informe (`Sección 1`), `go-tacna-frontend#131`, `#132`, `#134`, `#135` | **`177 / 177`** pruebas unitarias (`0 fail`), **`9 / 9`** E2E Playwright (`0` errores consola/página), `vite build` (`2.01 s`, `2124` módulos), `6` hallazgos cerrados (`QA-01`..`08`) y `9` rutas SPA verificadas | **Verificada en `develop` (`3e3d632`); pendiente ampliar E2E a `T057`/`T058`/`T060` y promover a producción** |
| **Pruebas móviles, APK firmado y campo en Tacna** | `T103`, `T073`, `T104`, `T105`, `T107` | Planificadas en `PRB-042` a `PRB-045` ([plan-de-pruebas.md](../plan-de-pruebas.md)) e informes de fases `6.1`–`6.4` en `go-tacna-movil` (`b8ec5d8`, `PR #13`–`#19`) | `go-tacna-movil` (`b8ec5d8`) integra seguimiento por plan gratuito/Premium (`PR #13`), alertas locales de cercanía y capacidad nominal (`PR #14`), aceptación técnica `6.1` (`PR #15`), ensayo parcial `6.2` en `Samsung SM-A556E` (`20 min 06 s`, batería `75 %` → `73 %` sin USB y reconexión Wi-Fi automática en `7.7–15.2 s`, `PR #16`), fix de restauración de sesión `Q63-01` (`PR #17`), pulido visual/accesibilidad `150 %` (`PR #18`) y **APK firmado `pe.gotacna.movil` v1.0.0 (`versionCode: 2`, `apksigner` OK)** probado en Samsung con Google Maps, catálogo y sesión sobre Wi-Fi y LTE (`PR #19`). Automatización: **`tsc --noEmit` y `expo lint` sin errores**, **`32/32` smoke** y **`70/70` UI Jest (`14/14` suites)** (`102/102`). Pendiente para `6.5`: corregir ausencia de `route:joined` en el WebSocket público (`www.go-tacna.site`), asignar unidad en producción y ejecutar recorrido real de `60 min` en calle con medición de datos móviles (`MB/h`) | **Cierre parcial de APK firmado (`b8ec5d8`, `102/102` tests); bloqueado seguimiento público (`route:joined`) y pendiente campo de `60 min` (`T073`, `T104`, `T105`)** |