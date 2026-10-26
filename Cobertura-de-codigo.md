# Cobertura de código

Cobertura de líneas de **Web, Android y Backend** de Solventa frente al objetivo recomendado del **80 %**.

**Semana:** 19 al 25 de octubre de 2026, hora de Colombia (UTC−5).

**Última medición:** 25/10/2026 20:49 en Colombia; 26/10/2026 01:49 UTC.

![Cobertura de líneas de Solventa: Web 90,03 %, Android 77,11 % y Backend 90,33 %, frente al objetivo recomendado del 80 %](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.png?corte=2026-10-25)

[Descargar gráfico PNG](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.png?corte=2026-10-25) · [Descargar gráfico SVG](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.svg?corte=2026-10-25) · [Consultar datos y evidencia](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/mediciones.json?corte=2026-10-25)

## Resultados

| Repositorio | Líneas cubiertas / medidas | Líneas | Ramas | Objetivo | Reporte de cobertura | Ejecución de referencia |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| Web | 3.368 / 3.741 | **90,03 %** | 88,03 % | 80 % | [Vitest / V8](https://github.com/JazminCorAndes/solventa-web-pf2/runs/121357865651) | [Ejecución correcta · PR #62](https://github.com/JazminCorAndes/solventa-web-pf2/actions/runs/40252849911) |
| Android | 1.614 / 2.093 | **77,11 %** | 67,96 % | 80 % | [JaCoCo JVM](https://github.com/JUANES545/solventa-app-pf2/runs/121332368999) | [Ejecución correcta · PR #47](https://github.com/JUANES545/solventa-app-pf2/actions/runs/40247320253) |
| Backend | 6.860 / 7.594 | **90,33 %** | 75,23 % | 80 % | [Coverage.py por módulo](https://github.com/Migue765/backend-solventa/runs/121356382854) | [Ejecución correcta · PR #62](https://github.com/Migue765/backend-solventa/actions/runs/40252324848) |

Web y Backend superan el objetivo en líneas. **Android queda a 2,89 puntos porcentuales del 80 %.** En ramas, Android y el agregado de Backend quedan por debajo del objetivo. Las ejecuciones terminaron correctamente; el 80 % es una referencia de mejora, no una condición de integración.

**Alcance del corte:** revisiones integradas en `develop`, con el mismo árbol que las revisiones medidas. Web y Backend incluyen sus respectivos PR #62; Android corresponde al PR #47. Este informe no acredita disponibilidad, despliegue ni aceptación funcional en producción.

### Comparación con el corte anterior

| Repositorio | Corte anterior | Esta semana |
| --- | ---: | ---: |
| Web | 88,02 % · 1.969 / 2.237 líneas | 90,03 % · 3.368 / 3.741 líneas |
| Android | 85,04 % · 489 / 575 líneas | 77,11 % · 1.614 / 2.093 líneas |
| Backend | 89,28 % · 4.230 / 4.738 líneas | 90,33 % · 6.860 / 7.594 líneas |

El corte anterior corresponde al 18/10/2026 en Colombia, publicado el 19/10 en UTC. Ahora medimos más código en los tres repositorios y Backend incluye Pólizas. La comparación muestra los porcentajes y sus denominadores; no demuestra por sí sola una mejora o regresión funcional.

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
| BFF Web | 1.668 / 1.933 | 86,29 % | 75,70 % |
| Cotización | 2.102 / 2.332 | 90,14 % | 67,15 % |
| Identidad | 1.591 / 1.659 | 95,90 % | 83,69 % |
| Perfilamiento | 483 / 540 | 89,44 % | 78,57 % |
| Pólizas | 179 / 185 | 96,76 % | 84,38 % |
| **Total** | **6.860 / 7.594** | **90,33 %** | **75,23 %** |

Scripts queda por debajo del objetivo en líneas. El total de ramas corresponde a **978 / 1.300**, no al promedio de los porcentajes de la tabla.

## Trazabilidad

Tomamos los contadores de los checks **Cobertura** de Jenkins publicados en GitHub. Comprobamos la identidad de las aplicaciones de CI, el resultado correcto de Cobertura y de la validación completa de Jenkins, y las ejecuciones correctas de GitHub Actions. También comparamos los árboles completos de las revisiones medidas con los commits de integración en `develop`.

| Repositorio | Revisión medida | Referencia integrada en develop | Fecha de medición (UTC) |
| --- | --- | --- | --- |
| Web | [`065cd84`](https://github.com/JazminCorAndes/solventa-web-pf2/commit/065cd84ffea13ff8cb1b3b82e93105e96060f181) | [`f5831d8`](https://github.com/JazminCorAndes/solventa-web-pf2/commit/f5831d8a61396541cfd6ea17b1345921d1717ba7) · [PR #62](https://github.com/JazminCorAndes/solventa-web-pf2/pull/62) | 26/10/2026 01:49 |
| Android | [`4218850`](https://github.com/JUANES545/solventa-app-pf2/commit/4218850585c6069d7fc631fe2bb7755ef16ffdf5) | [`04047e3`](https://github.com/JUANES545/solventa-app-pf2/commit/04047e3cca6603fb0ed4b734d060e863ee5ec5b7) · [PR #47](https://github.com/JUANES545/solventa-app-pf2/pull/47) | 26/10/2026 00:10 |
| Backend | [`74fe8bc`](https://github.com/Migue765/backend-solventa/commit/74fe8bc72db1da1dca407a677a0876aa78ee4dba) | [`761d64e`](https://github.com/Migue765/backend-solventa/commit/761d64ec7d0663ccc4de8634f6f844332b0ad452) · [PR #62](https://github.com/Migue765/backend-solventa/pull/62) | 26/10/2026 01:47 |

Estas horas UTC corresponden a la noche del 25 de octubre en Colombia. Conservamos contadores, extractos de los resúmenes, resultados y revisiones con el gráfico en [mediciones.json](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/mediciones.json?corte=2026-10-25). Los checks enlazados conservan los resúmenes originales; los informes HTML completos requieren acceso privado a Jenkins.

No ejecutamos de nuevo las pruebas para preparar este informe. Usamos las mediciones de CI indicadas y no incluimos cambios locales sin publicar.

## Actualización

Esta página muestra un corte fechado, no un indicador en tiempo real. Al actualizar la cobertura, comprobamos los checks y revisiones y reemplazamos gráfico, datos y tablas del mismo corte. El historial de la wiki conserva los cortes anteriores.
