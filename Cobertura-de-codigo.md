# Cobertura de código

Cobertura de líneas de **Web, Android y Backend** de Solventa frente al objetivo recomendado del **80 %**.

**Actualización:** 19/10/2026 00:07 UTC.

![Cobertura de código de Solventa: Web 88,02 %, Android 85,04 % y Backend 89,28 %](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.png)

[Descargar gráfico PNG](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.png) · [Descargar gráfico SVG](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.svg) · [Consultar datos y evidencia](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/mediciones.json)

## Resultados

| Repositorio | Líneas cubiertas / medidas | Cobertura | Objetivo | Reporte de cobertura | Ejecución de referencia |
| --- | ---: | ---: | ---: | --- | --- |
| Web | 1.969 / 2.237 | **88,02 %** | 80 % | [Vitest / V8](https://github.com/JazminCorAndes/solventa-web-pf2/runs/117816470607) | [Ejecución correcta](https://github.com/JazminCorAndes/solventa-web-pf2/actions/runs/39175348555) |
| Android | 489 / 575 | **85,04 %** | 80 % | [JaCoCo JVM](https://github.com/JUANES545/solventa-app-pf2/runs/117826856601) | [Ejecución correcta · PR #36](https://github.com/JUANES545/solventa-app-pf2/actions/runs/39178577953) |
| Backend | 4.230 / 4.738 | **89,28 %** | 80 % | [Coverage.py por módulo](https://github.com/Migue765/backend-solventa/runs/117813730857) | [Ejecución correcta](https://github.com/Migue765/backend-solventa/actions/runs/39174562844) |

Los tres repositorios superan la referencia del 80 % en líneas. Android incorpora pruebas JVM de formularios Compose, navegación, sesión y contrato HTTP. La cobertura mide ejecución del código instrumentado; se complementa con las pruebas funcionales y de interfaz.

**Referencia Android:** [PR #36](https://github.com/JUANES545/solventa-app-pf2/pull/36), integrado en `develop`. El porcentaje corresponde a esta revisión validada, no a la versión estable 0.3.0.

## Cómo leer las cifras

- **Métrica:** líneas ejecutadas por las pruebas divididas entre líneas medidas, multiplicadas por 100. Se muestran dos decimales y no se promedian los tres repositorios.
- **Web:** código instrumentado por Angular/Vitest V8.
- **Android:** cobertura de pruebas unitarias JVM mediante JaCoCo. Las pruebas instrumentadas de interfaz se ejecutan por separado y no se suman a este porcentaje.
- **Backend:** total ponderado de los scripts y servicios medidos. Se suman sus líneas cubiertas y sus líneas totales; no se hace un promedio simple de porcentajes. Los servicios sin implementación no forman parte de la medición.
- **Objetivo:** el 80 % es una referencia de mejora del equipo, no una nueva condición de integración.

### Detalle de Backend

| Módulo | Líneas cubiertas / medidas | Cobertura |
| --- | ---: | ---: |
| Scripts | 209 / 256 | 81,64 % |
| BFF Móvil | 438 / 453 | 96,69 % |
| BFF Web | 1.100 / 1.254 | 87,72 % |
| Cotización | 1.587 / 1.756 | 90,38 % |
| Identidad | 712 / 728 | 97,80 % |
| Perfilamiento | 184 / 291 | 63,23 % |
| **Total** | **4.230 / 4.738** | **89,28 %** |

## Trazabilidad

Los reportes provienen de los checks **Cobertura** de Jenkins publicados en GitHub. Se verificaron su resultado correcto, la revisión compilada y la identidad de la aplicación de CI. En Web y Backend se verificó la igualdad del árbol con sus versiones estables. La medición Android corresponde al PR #36 validado en CI y Jenkins; se identifica por separado para no atribuirla a una versión estable anterior.

| Repositorio | Revisión medida | Referencia del código | Fecha de medición (UTC) |
| --- | --- | --- | --- |
| Web | [`79c808f`](https://github.com/JazminCorAndes/solventa-web-pf2/commit/79c808f4a8e9421edd70e41a0cba46728bf1a454) | [`master · 78458e4`](https://github.com/JazminCorAndes/solventa-web-pf2/commit/78458e49ef6a81754ceb9ab230eac6029605ae98) | 18/10/2026 23:09 |
| Android | [`7ce2028`](https://github.com/JUANES545/solventa-app-pf2/commit/7ce2028edacdf453c043b14cfdb0271f901bcbb1) | [PR #36 · pruebas de cobertura](https://github.com/JUANES545/solventa-app-pf2/pull/36) | 19/10/2026 00:02 |
| Backend | [`7c8354d`](https://github.com/Migue765/backend-solventa/commit/7c8354deeafc1419056d6e0a9ca15b2b5cd9feb5) | [`main · f7aa699`](https://github.com/Migue765/backend-solventa/commit/f7aa699e959ace49360f5e2ac24f92fd40ac44ec) | 18/10/2026 22:58 |

Los resúmenes originales y contadores se conservan con el gráfico en [mediciones.json](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/mediciones.json). Los informes HTML completos continúan disponibles en Jenkins para el equipo con acceso.

## Actualización

Esta página muestra un corte fechado, no un indicador en tiempo real. Al actualizar la cobertura, se verifican los nuevos checks y revisiones, y se reemplazan conjuntamente gráfico, datos y tablas. Para el informe se utiliza el PNG descargable de ese mismo corte.
