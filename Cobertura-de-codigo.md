# Cobertura de código

**Corte:** 9 al 15 de noviembre de 2026, Colombia (UTC-5).
**Origen:** nuevas mediciones locales sobre las revisiones publicadas e integradas indicadas abajo; no son ejecuciones de Jenkins ni un indicador del último `develop`.

![Cobertura de líneas de Web, Android y Backend](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.png?corte=2026-11-15-local)

[Descargar PNG](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.png?corte=2026-11-15-local) · [Datos del corte](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/mediciones.json?corte=2026-11-15-local)

| Repositorio | Líneas cubiertas / medidas | Líneas | Ramas | Pruebas correctas / fallidas / omitidas | Revisión medida |
| --- | ---: | ---: | ---: | ---: | --- |
| Web | 6,510 / 7,074 | **92,03 %** | 87,98 % | 1443 / 0 / 0 | [`e8b0a90`](https://github.com/JazminCorAndes/solventa-web-pf2/commit/e8b0a90d73889395fabdcdb2b3cf534cfd49cf19) |
| Android | 6,105 / 6,766 | **90,23 %** | 77,03 % | 533 / 0 / 1 | [`ab74384`](https://github.com/JUANES545/solventa-app-pf2/commit/ab743849a00e91e538757823215649005677a004) |
| Backend | 11,814 / 13,377 | **88,32 %** | 68,40 % | 2050 / 0 / 3 | [`2406ee8`](https://github.com/Migue765/backend-solventa/commit/2406ee8711bb6331076379e13800c9ed232d8d32) |

## Alcance

La referencia es **80 %**. Calculamos líneas o ramas cubiertas / medidas; no promediamos repositorios. En Backend sumamos contadores de módulos disjuntos.

- **Web:** Angular/Vitest V8. No incluye Cypress ni servicios externos.
- **Android:** JaCoCo JVM, clases debug transformadas por Hilt. Sin emulador, pruebas UI ni instalación.
- **Backend:** Scripts Python y nueve servicios. Suma de contadores disjuntos; sin promedio de porcentajes.

Estas revisiones no incluyen el PR web [#93](https://github.com/JazminCorAndes/solventa-web-pf2/pull/93), los PR backend [#114](https://github.com/Migue765/backend-solventa/pull/114) y [#129](https://github.com/Migue765/backend-solventa/pull/129), ni los cambios Android de la demo local. Seguían sin integrar al iniciar las mediciones.

Durante el trabajo, Backend integró el [PR #118](https://github.com/Migue765/backend-solventa/pull/118) en `develop` (`a6c7c0f`). Este corte conserva la revisión medida `2406ee8`; no atribuimos estas cifras al código nuevo.

Los archivos sin instrumentación no equivalen a 0 %. La cobertura no acredita E2E, cámara/GPS, disponibilidad en AWS ni aceptación productiva.

## Backend por módulo

| Módulo | Líneas cubiertas / medidas | Líneas | Ramas |
| --- | ---: | ---: | ---: |
| Scripts | 266 / 338 | 78,70 % | 73,85 % |
| asistencias | 303 / 332 | 91,27 % | 68,97 % |
| bff-movil | 696 / 835 | 83,35 % | 55,49 % |
| bff-web | 2532 / 3031 | 83,54 % | 64,02 % |
| cotizacion | 3209 / 3484 | 92,11 % | 73,79 % |
| identidad | 1619 / 1688 | 95,91 % | 83,90 % |
| notificaciones | 361 / 398 | 90,70 % | 66,18 % |
| perfilamiento | 1312 / 1457 | 90,05 % | 73,51 % |
| polizas | 179 / 185 | 96,76 % | 84,38 % |
| siniestros | 1337 / 1629 | 82,07 % | 52,23 % |

## Trazabilidad

El [JSON del corte](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/mediciones.json?corte=2026-11-15-local) conserva SHA, árbol, comandos, resultados, contadores y hashes de los XML. Web coteja líneas XML con HTML de V8 y toma las ramas del HTML; Android usa JaCoCo JVM; Backend usa coverage.py por módulo.

Los resúmenes de CI anteriores permanecen en GitHub: [Web PR #90](https://github.com/JazminCorAndes/solventa-web-pf2/runs/133009489003), [Android PR #67](https://github.com/JUANES545/solventa-app-pf2/runs/130161534841) y [Backend PR #115](https://github.com/Migue765/backend-solventa/runs/132922655408). Sus artefactos detallados ya no estaban en Jenkins; no atribuimos estas mediciones locales a esos checks.

Conservamos los cortes anteriores en el historial de esta wiki. Este es un informe fechado, no un indicador en tiempo real.
