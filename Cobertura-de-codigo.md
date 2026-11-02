# Cobertura de código

Cobertura de líneas de **Web, Android y Backend** de Solventa frente al objetivo recomendado del **80 %**.

**Corte:** cierre del Sprint 2, 1 de noviembre de 2026, hora de Colombia (UTC−5).

**Última medición:** 01/11/2026 21:09 en Colombia; 02/11/2026 02:09 UTC.

![Cobertura de líneas de Solventa: Web 89,86 %, Android JVM 97,56 % y Backend 90,61 %, frente al objetivo recomendado del 80 %](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.png?corte=2026-11-01-r2)

[Descargar gráfico PNG](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.png?corte=2026-11-01-r2) · [Descargar gráfico SVG](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.svg?corte=2026-11-01-r2) · [Consultar datos y evidencia](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/mediciones.json?corte=2026-11-01-r2)

## Resultados

| Repositorio | Líneas cubiertas / medidas | Líneas | Ramas | Objetivo | Reporte de cobertura | Ejecución de referencia |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| Web | 3.776 / 4.202 | **89,86 %** | 87,98 % | 80 % | [Vitest / V8](https://github.com/JazminCorAndes/solventa-web-pf2/runs/125034045137) | [Ejecución correcta · PR #74](https://github.com/JazminCorAndes/solventa-web-pf2/actions/runs/41367419007) |
| Android | 2.043 / 2.094 | **97,56 %** | 89,93 % | 80 % | [JaCoCo JVM](https://github.com/JUANES545/solventa-app-pf2/runs/125037571701) | [Ejecución correcta · PR #54](https://github.com/JUANES545/solventa-app-pf2/actions/runs/41369525086) |
| Backend | 9.197 / 10.150 | **90,61 %** | 74,79 % | 80 % | [Coverage.py por módulo](https://github.com/Migue765/backend-solventa/runs/125054210693) | [Ejecución correcta · main 2.2.2](https://github.com/Migue765/backend-solventa/actions/runs/41376293586) |

Los tres repositorios superan el objetivo en líneas. Web y Android también lo superan en ramas; el agregado de Backend queda en **74,79 %**. Las ejecuciones terminaron correctamente; el 80 % es una referencia de mejora, no una nueva condición de integración.

**Alcance del corte:** Web PR #74, Android PR #54 y Backend PR #78, integrados y con el mismo árbol de archivos que sus revisiones medidas. En Backend verificamos también el árbol de `main` 2.2.2 y la sincronización con `develop` del PR #79. No incluimos el PR #75 de Web, todavía abierto al verificar este corte. Este informe no acredita disponibilidad, despliegue ni aceptación funcional en producción.

### Ejecución de pruebas

| Repositorio | Correctas | Fallidas | Omitidas | Total |
| --- | ---: | ---: | ---: | ---: |
| Web | 883 | 0 | 0 | 883 |
| Android JVM | 256 | 0 | 1 | 257 |
| Backend | 1.653 | 0 | 15 | 1.668 |

Los conteos de esta tabla corresponden a **Jenkins**, la misma ejecución que calculó cada cobertura. La validación completa de Jenkins también terminó correctamente: [Web](https://github.com/JazminCorAndes/solventa-web-pf2/runs/125033926385), [Android](https://github.com/JUANES545/solventa-app-pf2/runs/125037541825) y [Backend](https://github.com/Migue765/backend-solventa/runs/125053809257).

Contrastamos los artefactos de GitHub Actions disponibles: contienen JUnit, pero no los XML de cobertura. En Backend, `backend-test-reports` de la ejecución `41376293586` registra **1.667 correctas, 0 fallidas y 1 omitida**. Jenkins registra 15 omitidas en su ejecución; conservamos ambas cifras por separado, sin atribuir el conteo de Actions a la cobertura de Jenkins.

### Comparación con el corte anterior

| Repositorio | 25 de octubre | 1 de noviembre |
| --- | ---: | ---: |
| Web | 90,03 % · 3.368 / 3.741 líneas | 89,86 % · 3.776 / 4.202 líneas |
| Android | 77,11 % · 1.614 / 2.093 líneas | 97,56 % · 2.043 / 2.094 líneas |
| Backend | 90,33 % · 6.860 / 7.594 líneas | 90,61 % · 9.197 / 10.150 líneas |

Android incorpora nuevas pruebas y corrige el informe para medir las clases transformadas por Hilt. Web y Backend amplían el código medido. La comparación muestra los porcentajes y sus denominadores; no demuestra por sí sola una mejora o regresión funcional.

## Cómo leer las cifras

- **Métrica del gráfico:** líneas ejecutadas por las pruebas divididas entre líneas medidas, multiplicadas por 100. Mostramos dos decimales y no promediamos los tres repositorios. Las tablas incluyen también cobertura de ramas.
- **Web:** código instrumentado por Angular/Vitest V8. El porcentaje no incluye Cypress, pruebas E2E, servicios externos ni archivos ajenos al universo instrumentado.
- **Android:** cobertura de pruebas unitarias JVM mediante JaCoCo, sobre las clases transformadas por Hilt. La configuración excluye clases generadas de recursos, `BuildConfig`, manifiestos e inyección Hilt/Dagger. Las pruebas instrumentadas de interfaz tienen sus propios resultados y no se suman a este porcentaje.
- **Backend:** total ponderado de `scripts` y `src` de seis servicios implementados con pruebas: BFF Móvil, BFF Web, Cotización, Identidad, Perfilamiento y Pólizas. Sumamos líneas cubiertas y líneas totales; aplicamos el mismo criterio a las ramas. No medimos todo el repositorio: quedan fuera los servicios sin implementación, dependencias externas y archivos fuera de esos directorios.
- **Objetivo:** el 80 % es una referencia de mejora del equipo, no una nueva condición de integración.

### Detalle de Backend

| Módulo | Líneas cubiertas / medidas | Líneas | Ramas |
| --- | ---: | ---: | ---: |
| Scripts | 266 / 338 | 78,70 % | 73,85 % |
| BFF Móvil | 571 / 607 | 94,07 % | 80,68 % |
| BFF Web | 2.318 / 2.700 | 85,85 % | 71,27 % |
| Cotización | 2.932 / 3.175 | 92,35 % | 72,54 % |
| Identidad | 1.619 / 1.688 | 95,91 % | 83,90 % |
| Perfilamiento | 1.312 / 1.457 | 90,05 % | 73,51 % |
| Pólizas | 179 / 185 | 96,76 % | 84,38 % |
| **Total** | **9.197 / 10.150** | **90,61 %** | **74,79 %** |

Scripts queda por debajo del objetivo en líneas. El total de ramas corresponde a **1.433 / 1.916**, no al promedio de los porcentajes de la tabla.

## Trazabilidad

Tomamos los contadores de los checks **Cobertura** de Jenkins publicados en GitHub. Comprobamos la identidad de las aplicaciones de CI, el resultado correcto de Cobertura y de la validación completa de Jenkins, y las ejecuciones correctas de GitHub Actions. También comparamos los árboles completos de las revisiones medidas con los commits de integración en `develop`.

| Repositorio | Revisión medida | Referencia integrada en develop | Fecha de medición (UTC) |
| --- | --- | --- | --- |
| Web | [`c4df1b5`](https://github.com/JazminCorAndes/solventa-web-pf2/commit/c4df1b5bb7c6111377aedc896f33ffbfa310e266) | [`5a8bea3`](https://github.com/JazminCorAndes/solventa-web-pf2/commit/5a8bea37261c4ce2a209bcab9a0c8545fba17b11) · [PR #74](https://github.com/JazminCorAndes/solventa-web-pf2/pull/74) | 02/11/2026 00:44 |
| Android | [`b41c075`](https://github.com/JUANES545/solventa-app-pf2/commit/b41c07541768b6ac26d1b2bf00bc5bdc045f71fb) | [`855a47b`](https://github.com/JUANES545/solventa-app-pf2/commit/855a47ba39185f3ccafcbcc164561b8c795f4a42) · [PR #54](https://github.com/JUANES545/solventa-app-pf2/pull/54) | 02/11/2026 01:05 |
| Backend | [`8bd9a60`](https://github.com/Migue765/backend-solventa/commit/8bd9a60d53b2bdae00b54e0ece5341bc7308f24d) | [`84d8bca`](https://github.com/Migue765/backend-solventa/commit/84d8bca4da9ba601352f74944363ec3acc6b4f95) · [PR #78](https://github.com/Migue765/backend-solventa/pull/78) y [PR #79](https://github.com/Migue765/backend-solventa/pull/79) | 02/11/2026 02:09 |

Estas horas UTC corresponden a la noche del 1 de noviembre en Colombia. Backend comparte el árbol `766b83fe19adcfd5f0f56d05e4b7cbb9e2b39b47` entre la revisión medida, `develop` y [`main 7f45e47`](https://github.com/Migue765/backend-solventa/commit/7f45e476ec5da02ae003554334d41efa420e8e65). Android comparte el árbol `f8ae0af04c0a7fca51ca3aa8b8b59c6f89c6d260` entre la revisión medida y su integración.

Conservamos contadores, extractos de los resúmenes, resultados y SHA completos con el gráfico en [mediciones.json](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/mediciones.json?corte=2026-11-01-r2). Los checks enlazados conservan los resúmenes originales; los informes HTML completos requieren acceso privado a Jenkins.

Fuentes del alcance: [configuración JaCoCo Android](https://github.com/JUANES545/solventa-app-pf2/blob/b41c07541768b6ac26d1b2bf00bc5bdc045f71fb/app/build.gradle.kts) y [comandos de medición Backend](https://github.com/Migue765/backend-solventa/blob/8bd9a60d53b2bdae00b54e0ece5341bc7308f24d/scripts/jenkins-tests.sh).

No ejecutamos de nuevo las pruebas para preparar este informe. Usamos las mediciones de CI indicadas y no incluimos cambios locales sin publicar.

## Actualización

Esta página muestra un corte fechado, no un indicador en tiempo real. Al actualizar la cobertura, comprobamos los checks y revisiones y reemplazamos gráfico, datos y tablas del mismo corte. El historial de la wiki conserva los cortes anteriores.
