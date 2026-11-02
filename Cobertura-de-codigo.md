# Cobertura de código

Cobertura de líneas de **Web, Android y Backend** de Solventa frente al objetivo recomendado del **80 %**.

**Corte:** cierre del Sprint 2, 1 de noviembre de 2026, hora de Colombia (UTC−5).

**Última medición:** 01/11/2026 22:16 en Colombia; 02/11/2026 03:16 UTC.

![Cobertura de líneas de Solventa: Web 91,97 %, Android JVM 97,56 % y Backend 90,61 %, frente al objetivo recomendado del 80 %](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.png?corte=2026-11-01-r3)

[Descargar gráfico PNG](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.png?corte=2026-11-01-r3) · [Descargar gráfico SVG](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.svg?corte=2026-11-01-r3) · [Consultar datos y evidencia](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/mediciones.json?corte=2026-11-01-r3)

## Resultados

| Repositorio | Líneas cubiertas / medidas | Líneas | Ramas | Objetivo | Reporte de cobertura | Ejecución de referencia |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| Web | 4.743 / 5.157 | **91,97 %** | 89,48 % | 80 % | [Vitest / V8](https://github.com/JazminCorAndes/solventa-web-pf2/runs/125069895124) | [Ejecución correcta · PR #75](https://github.com/JazminCorAndes/solventa-web-pf2/actions/runs/41380053373) |
| Android | 2.043 / 2.094 | **97,56 %** | 89,93 % | 80 % | [JaCoCo JVM](https://github.com/JUANES545/solventa-app-pf2/runs/125037571701) | [Ejecución correcta · PR #54](https://github.com/JUANES545/solventa-app-pf2/actions/runs/41369525086) |
| Backend | 9.441 / 10.419 | **90,61 %** | 74,97 % | 80 % | [Coverage.py por módulo](https://github.com/Migue765/backend-solventa/runs/125071838390) | [Ejecución correcta · PR #80](https://github.com/Migue765/backend-solventa/actions/runs/41380775408) |

Los tres repositorios superan el objetivo en líneas. Web y Android también lo superan en ramas; el agregado de Backend queda en **74,97 %**. Las ejecuciones terminaron correctamente; el 80 % es una referencia de mejora, no una nueva condición de integración.

**Alcance del corte:** Web PR #75, Android PR #54 y Backend PR #80, integrados en `develop` y con el mismo árbol de archivos que sus revisiones medidas. Este corte acredita la cobertura de esas revisiones; no acredita publicación de nuevas versiones, disponibilidad, despliegue ni aceptación funcional en producción.

### Ejecución de pruebas

| Repositorio | Correctas | Fallidas | Omitidas | Total |
| --- | ---: | ---: | ---: | ---: |
| Web | 1.135 | 0 | 0 | 1.135 |
| Android JVM | 256 | 0 | 1 | 257 |
| Backend | 1.714 | 0 | 15 | 1.729 |

Los conteos de esta tabla corresponden a **Jenkins**, la misma ejecución que calculó cada cobertura. La validación completa de Jenkins también terminó correctamente: [Web](https://github.com/JazminCorAndes/solventa-web-pf2/runs/125069764238), [Android](https://github.com/JUANES545/solventa-app-pf2/runs/125037541825) y [Backend](https://github.com/Migue765/backend-solventa/runs/125071390273).

Contrastamos los artefactos de GitHub Actions disponibles: contienen JUnit, pero no los XML de cobertura. En Backend, `backend-test-reports` de la ejecución `41380775408` registra **1.728 correctas, 0 fallidas y 1 omitida**. Jenkins registra 15 omitidas en su ejecución; conservamos ambas cifras por separado, sin atribuir el conteo de Actions a la cobertura de Jenkins.

En Web, Actions confirma las **1.135 pruebas unitarias correctas**. Jenkins informa además **47 pruebas Cypress UI correctas**, sin fallidas ni omitidas; no las sumamos a las unitarias ni a los contadores de cobertura.

### Comparación con el corte anterior

| Repositorio | 25 de octubre | 1 de noviembre |
| --- | ---: | ---: |
| Web | 90,03 % · 3.368 / 3.741 líneas | 91,97 % · 4.743 / 5.157 líneas |
| Android | 77,11 % · 1.614 / 2.093 líneas | 97,56 % · 2.043 / 2.094 líneas |
| Backend | 90,33 % · 6.860 / 7.594 líneas | 90,61 % · 9.441 / 10.419 líneas |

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
| BFF Web | 2.359 / 2.751 | 85,75 % | 71,24 % |
| Cotización | 3.135 / 3.393 | 92,40 % | 73,33 % |
| Identidad | 1.619 / 1.688 | 95,91 % | 83,90 % |
| Perfilamiento | 1.312 / 1.457 | 90,05 % | 73,51 % |
| Pólizas | 179 / 185 | 96,76 % | 84,38 % |
| **Total** | **9.441 / 10.419** | **90,61 %** | **74,97 %** |

Scripts queda por debajo del objetivo en líneas. El total de ramas corresponde a **1.489 / 1.986**, no al promedio de los porcentajes de la tabla.

## Trazabilidad

Tomamos los contadores de los checks **Cobertura** de Jenkins publicados en GitHub. Comprobamos la identidad de las aplicaciones de CI, el resultado correcto de Cobertura y de la validación completa de Jenkins, y las ejecuciones correctas de GitHub Actions. También comparamos los árboles completos de las revisiones medidas con los commits de integración en `develop`.

| Repositorio | Revisión medida | Referencia integrada en develop | Fecha de medición (UTC) |
| --- | --- | --- | --- |
| Web | [`2a24b61`](https://github.com/JazminCorAndes/solventa-web-pf2/commit/2a24b61f446c46ae8547a2f4fa7193e49c5f217a) | [`2393b36`](https://github.com/JazminCorAndes/solventa-web-pf2/commit/2393b3649cd9884c9ffa1a868e4c7cd28902a5d7) · [PR #75](https://github.com/JazminCorAndes/solventa-web-pf2/pull/75) | 02/11/2026 03:02 |
| Android | [`b41c075`](https://github.com/JUANES545/solventa-app-pf2/commit/b41c07541768b6ac26d1b2bf00bc5bdc045f71fb) | [`855a47b`](https://github.com/JUANES545/solventa-app-pf2/commit/855a47ba39185f3ccafcbcc164561b8c795f4a42) · [PR #54](https://github.com/JUANES545/solventa-app-pf2/pull/54) | 02/11/2026 01:05 |
| Backend | [`2a6dc86`](https://github.com/Migue765/backend-solventa/commit/2a6dc864459771e77817c9ef2a4034849f142328) | [`411ee82`](https://github.com/Migue765/backend-solventa/commit/411ee82930e3eee6f19e9c1aa5b749dc8d7ad541) · [PR #80](https://github.com/Migue765/backend-solventa/pull/80) | 02/11/2026 03:16 |

Estas horas UTC corresponden a la noche del 1 de noviembre en Colombia. Comprobamos la igualdad del árbol completo entre cada revisión medida y su integración: Web `84ae1ab616db2d6fafdcdbbd4b108b28b41844e9`, Backend `062d0e78087ea1af5f5e133210d43c4ec534fb4e` y Android `f8ae0af04c0a7fca51ca3aa8b8b59c6f89c6d260`.

Conservamos contadores, extractos de los resúmenes, resultados y SHA completos con el gráfico en [mediciones.json](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/mediciones.json?corte=2026-11-01-r3). Los checks enlazados conservan los resúmenes originales; los informes HTML completos requieren acceso privado a Jenkins.

Fuentes del alcance: [configuración JaCoCo Android](https://github.com/JUANES545/solventa-app-pf2/blob/b41c07541768b6ac26d1b2bf00bc5bdc045f71fb/app/build.gradle.kts) y [comandos de medición Backend](https://github.com/Migue765/backend-solventa/blob/2a6dc864459771e77817c9ef2a4034849f142328/scripts/jenkins-tests.sh).

No ejecutamos de nuevo las pruebas para preparar este informe. Usamos las mediciones de CI indicadas y no incluimos cambios locales sin publicar.

## Actualización

Esta página muestra un corte fechado, no un indicador en tiempo real. Al actualizar la cobertura, comprobamos los checks y revisiones y reemplazamos gráfico, datos y tablas del mismo corte. El historial de la wiki conserva los cortes anteriores.
