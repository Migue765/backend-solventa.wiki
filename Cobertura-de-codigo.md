# Cobertura de código

Cobertura de líneas de **Web, Android y Backend** de Solventa frente al objetivo recomendado del **80 %**.

**Corte:** cierre del Sprint 2, 1 de noviembre de 2026, hora de Colombia (UTC−5).

**Última medición:** 01/11/2026 20:05 en Colombia; 02/11/2026 01:05 UTC.

![Cobertura de líneas de Solventa: Web 89,86 %, Android 97,56 % y Backend 90,14 %, frente al objetivo recomendado del 80 %](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.png?corte=2026-11-01)

[Descargar gráfico PNG](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.png?corte=2026-11-01) · [Descargar gráfico SVG](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.svg?corte=2026-11-01) · [Consultar datos y evidencia](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/mediciones.json?corte=2026-11-01)

## Resultados

| Repositorio | Líneas cubiertas / medidas | Líneas | Ramas | Objetivo | Reporte de cobertura | Ejecución de referencia |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| Web | 3.776 / 4.202 | **89,86 %** | 87,98 % | 80 % | [Vitest / V8](https://github.com/JazminCorAndes/solventa-web-pf2/runs/125034045137) | [Ejecución correcta · PR #74](https://github.com/JazminCorAndes/solventa-web-pf2/actions/runs/41367419007) |
| Android | 2.043 / 2.094 | **97,56 %** | 89,93 % | 80 % | [JaCoCo JVM](https://github.com/JUANES545/solventa-app-pf2/runs/125037571701) | [Ejecución correcta · PR #54](https://github.com/JUANES545/solventa-app-pf2/actions/runs/41369525086) |
| Backend | 8.218 / 9.117 | **90,14 %** | 72,90 % | 80 % | [Coverage.py por módulo](https://github.com/Migue765/backend-solventa/runs/125032028469) | [Ejecución correcta · PR #76](https://github.com/Migue765/backend-solventa/actions/runs/41367237114) |

Los tres repositorios superan el objetivo en líneas. Web y Android también lo superan en ramas; el agregado de Backend queda en **72,90 %**. Las ejecuciones terminaron correctamente; el 80 % es una referencia de mejora, no una nueva condición de integración.

**Alcance del corte:** Web PR #74, Android PR #54 y Backend PR #76, integrados en `develop` y con el mismo árbol de archivos que sus revisiones medidas. No incluimos el PR #75 de Web, todavía abierto al verificar este corte. Este informe no acredita disponibilidad, despliegue ni aceptación funcional en producción.

### Ejecución de pruebas

| Repositorio | Correctas | Fallidas | Omitidas | Total |
| --- | ---: | ---: | ---: | ---: |
| Web | 883 | 0 | 0 | 883 |
| Android JVM | 256 | 0 | 1 | 257 |
| Backend | 1.451 | 0 | 3 | 1.454 |

Los checks de cobertura enlazados arriba muestran estos conteos y la revisión compilada. La validación completa de Jenkins también terminó correctamente: [Web](https://github.com/JazminCorAndes/solventa-web-pf2/runs/125033926385), [Android](https://github.com/JUANES545/solventa-app-pf2/runs/125037541825) y [Backend](https://github.com/Migue765/backend-solventa/runs/125031572361).

### Comparación con el corte anterior

| Repositorio | 25 de octubre | 1 de noviembre |
| --- | ---: | ---: |
| Web | 90,03 % · 3.368 / 3.741 líneas | 89,86 % · 3.776 / 4.202 líneas |
| Android | 77,11 % · 1.614 / 2.093 líneas | 97,56 % · 2.043 / 2.094 líneas |
| Backend | 90,33 % · 6.860 / 7.594 líneas | 90,14 % · 8.218 / 9.117 líneas |

Android incorpora nuevas pruebas y corrige el informe para medir las clases transformadas por Hilt. Web y Backend amplían el código medido. La comparación muestra los porcentajes y sus denominadores; no demuestra por sí sola una mejora o regresión funcional.

## Cómo leer las cifras

- **Métrica del gráfico:** líneas ejecutadas por las pruebas divididas entre líneas medidas, multiplicadas por 100. Mostramos dos decimales y no promediamos los tres repositorios. Las tablas incluyen también cobertura de ramas.
- **Web:** código instrumentado por Angular/Vitest V8.
- **Android:** cobertura de pruebas unitarias JVM mediante JaCoCo. Las pruebas instrumentadas de interfaz se ejecutan por separado y no se suman a este porcentaje.
- **Backend:** total ponderado de los scripts y seis servicios medidos. Sumamos líneas cubiertas y líneas totales; aplicamos el mismo criterio a las ramas. Los servicios sin implementación no forman parte de la medición.
- **Objetivo:** el 80 % es una referencia de mejora del equipo, no una nueva condición de integración.

### Detalle de Backend

| Módulo | Líneas cubiertas / medidas | Líneas | Ramas |
| --- | ---: | ---: | ---: |
| Scripts | 266 / 338 | 78,70 % | 73,85 % |
| BFF Móvil | 571 / 607 | 94,07 % | 80,68 % |
| BFF Web | 2.078 / 2.431 | 85,48 % | 69,68 % |
| Cotización | 2.498 / 2.742 | 91,10 % | 68,55 % |
| Identidad | 1.607 / 1.676 | 95,88 % | 83,68 % |
| Perfilamiento | 1.019 / 1.138 | 89,54 % | 68,45 % |
| Pólizas | 179 / 185 | 96,76 % | 84,38 % |
| **Total** | **8.218 / 9.117** | **90,14 %** | **72,90 %** |

Scripts queda por debajo del objetivo en líneas. El total de ramas corresponde a **1.178 / 1.616**, no al promedio de los porcentajes de la tabla.

## Trazabilidad

Tomamos los contadores de los checks **Cobertura** de Jenkins publicados en GitHub. Comprobamos la identidad de las aplicaciones de CI, el resultado correcto de Cobertura y de la validación completa de Jenkins, y las ejecuciones correctas de GitHub Actions. También comparamos los árboles completos de las revisiones medidas con los commits de integración en `develop`.

| Repositorio | Revisión medida | Referencia integrada en develop | Fecha de medición (UTC) |
| --- | --- | --- | --- |
| Web | [`c4df1b5`](https://github.com/JazminCorAndes/solventa-web-pf2/commit/c4df1b5bb7c6111377aedc896f33ffbfa310e266) | [`5a8bea3`](https://github.com/JazminCorAndes/solventa-web-pf2/commit/5a8bea37261c4ce2a209bcab9a0c8545fba17b11) · [PR #74](https://github.com/JazminCorAndes/solventa-web-pf2/pull/74) | 02/11/2026 00:44 |
| Android | [`b41c075`](https://github.com/JUANES545/solventa-app-pf2/commit/b41c07541768b6ac26d1b2bf00bc5bdc045f71fb) | [`855a47b`](https://github.com/JUANES545/solventa-app-pf2/commit/855a47ba39185f3ccafcbcc164561b8c795f4a42) · [PR #54](https://github.com/JUANES545/solventa-app-pf2/pull/54) | 02/11/2026 01:05 |
| Backend | [`ad18a03`](https://github.com/Migue765/backend-solventa/commit/ad18a034955db4429f5d151e21ab5ffe6555824c) | [`4e0b715`](https://github.com/Migue765/backend-solventa/commit/4e0b7155dffccab53fc822988334c1e4bf1c33ff) · [PR #76](https://github.com/Migue765/backend-solventa/pull/76) | 02/11/2026 00:42 |

Estas horas UTC corresponden a la noche del 1 de noviembre en Colombia. Conservamos contadores, extractos de los resúmenes, resultados y revisiones con el gráfico en [mediciones.json](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/mediciones.json?corte=2026-11-01). Los checks enlazados conservan los resúmenes originales; los informes HTML completos requieren acceso privado a Jenkins.

No ejecutamos de nuevo las pruebas para preparar este informe. Usamos las mediciones de CI indicadas y no incluimos cambios locales sin publicar.

## Actualización

Esta página muestra un corte fechado, no un indicador en tiempo real. Al actualizar la cobertura, comprobamos los checks y revisiones y reemplazamos gráfico, datos y tablas del mismo corte. El historial de la wiki conserva los cortes anteriores.
