# Cobertura de código

Cobertura de líneas de **Web, Android y Backend** de Solventa frente al objetivo recomendado del **80 %**.

**Corte:** semana 1 del Sprint 3, 8 de noviembre de 2026, hora de Colombia (UTC-5).

**Última medición:** 08/11/2026 19:25 en Colombia; 09/11/2026 00:25 UTC.

![Cobertura de líneas de Solventa: Web 92,26 %, Android JVM 85,11 % y Backend 87,46 %, frente al objetivo recomendado del 80 %](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.png?corte=2026-11-08-s3s1)

[Descargar gráfico PNG](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.png?corte=2026-11-08-s3s1) · [Descargar gráfico SVG](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.svg?corte=2026-11-08-s3s1) · [Consultar datos y evidencia](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/mediciones.json?corte=2026-11-08-s3s1)

## Resultados

| Repositorio | Líneas cubiertas / medidas | Líneas | Ramas | Objetivo | Reporte de cobertura | Revisión medida |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| Web | 5.400 / 5.853 | **92,26 %** | 89,51 % | 80 % | [Vitest / V8](https://github.com/JazminCorAndes/solventa-web-pf2/runs/128911426901) | [`bd32751`](https://github.com/JazminCorAndes/solventa-web-pf2/commit/bd327510c57402acac6379c9377d555447ff80f5) |
| Android | 4.292 / 5.043 | **85,11 %** | 73,48 % | 80 % | [JaCoCo JVM](https://github.com/JUANES545/solventa-app-pf2/runs/128820473006) | [`6ca9d4f`](https://github.com/JUANES545/solventa-app-pf2/commit/6ca9d4f79d2aea65a759616b92109c101f64ca8d) |
| Backend | 11.267 / 12.882 | **87,46 %** | 67,43 % | 80 % | [Coverage.py por módulo](https://github.com/Migue765/backend-solventa/runs/128843465030) | [`ef6394f`](https://github.com/Migue765/backend-solventa/commit/ef6394f945df5ceb97392367d23bc9536f23e9f7) |

Los tres repositorios superan el objetivo recomendado en líneas. Web también lo supera en ramas. Android y Backend quedan por debajo en ramas. El porcentaje de Backend es un total ponderado calculado al sumar las líneas y ramas cubiertas y medidas de los módulos publicados por Jenkins; no es un promedio simple.

Las revisiones de Android y Backend fueron medidas antes del merge. Sus cambios quedaron integrados mediante los PR [#62](https://github.com/JUANES545/solventa-app-pf2/pull/62) y [#89](https://github.com/Migue765/backend-solventa/pull/89). La revisión Web medida coincide con `develop`. Este corte acredita cobertura de código integrado; no acredita publicación, disponibilidad en AWS ni aceptación funcional en producción.

### Ejecución de pruebas

| Repositorio | Correctas | Fallidas | Omitidas | Total |
| --- | ---: | ---: | ---: | ---: |
| Web, Vitest | 1.263 | 0 | 0 | 1.263 |
| Android JVM | 360 | 0 | 1 | 361 |
| Backend | 1.934 | 0 | 17 | 1.951 |

En la misma ejecución de Web, Jenkins informó además **59 pruebas Cypress UI correctas**, sin fallidas ni omitidas. Estas pruebas no se incluyen en la cobertura unitaria.

### Comparación con el corte anterior

| Repositorio | 1 de noviembre | 8 de noviembre |
| --- | ---: | ---: |
| Web | 91,97 % · 4.743 / 5.157 líneas | 92,26 % · 5.400 / 5.853 líneas |
| Android | 97,56 % · 2.043 / 2.094 líneas | 85,11 % · 4.292 / 5.043 líneas |
| Backend | 90,61 % · 9.441 / 10.419 líneas | 87,46 % · 11.267 / 12.882 líneas |

Web amplió el código medido y mantuvo cobertura superior al 90 %. Android incorporó reportes, evidencias, sincronización, notificaciones y asistencia, por lo que su universo medido creció de 2.094 a 5.043 líneas. Backend agregó Asistencias, Notificaciones y Siniestros al informe. La disminución porcentual de Android y Backend debe leerse junto con ese aumento del código medido; no demuestra por sí sola una regresión funcional.

## Cómo leer las cifras

- **Métrica del gráfico:** líneas ejecutadas por las pruebas divididas entre líneas medidas. No se promedian los tres repositorios.
- **Web:** código instrumentado por Angular/Vitest V8. Cypress y servicios externos quedan fuera del porcentaje.
- **Android:** pruebas unitarias JVM mediante JaCoCo. La instrumentación y las pruebas UI en dispositivo quedan fuera del porcentaje.
- **Backend:** total ponderado de scripts y diez módulos medidos. Se suman contadores publicados por Jenkins.
- **Objetivo:** 80 % es referencia de mejora y no condición nueva de integración.

### Detalle de Backend

| Módulo | Líneas cubiertas / medidas | Líneas | Ramas |
| --- | ---: | ---: | ---: |
| Scripts | 266 / 338 | 78,70 % | 73,85 % |
| Asistencias | 303 / 332 | 91,27 % | 68,97 % |
| BFF Móvil | 696 / 835 | 83,35 % | 55,49 % |
| BFF Web | 2.532 / 3.029 | 83,59 % | 64,02 % |
| Cotización | 3.191 / 3.472 | 91,91 % | 73,14 % |
| Identidad | 1.619 / 1.688 | 95,91 % | 83,90 % |
| Notificaciones | 361 / 398 | 90,70 % | 66,18 % |
| Perfilamiento | 1.312 / 1.457 | 90,05 % | 73,51 % |
| Pólizas | 179 / 185 | 96,76 % | 84,38 % |
| Siniestros | 808 / 1.148 | 70,38 % | 39,53 % |
| **Total ponderado** | **11.267 / 12.882** | **87,46 %** | **67,43 %** |

Siniestros queda por debajo de la referencia en líneas y ramas. Scripts queda por debajo en ambas métricas. El agregado de ramas corresponde a 1.733 / 2.570.

## Trazabilidad

Los datos provienen de los checks **Cobertura** publicados por Jenkins en GitHub. Cada check conserva el SHA, los contadores de cobertura y los resultados de pruebas. Los informes HTML/XML completos requieren acceso al Jenkins privado.

| Repositorio | Revisión medida | Referencia integrada en `develop` | Fecha de medición (Colombia) |
| --- | --- | --- | --- |
| Web | [`bd32751`](https://github.com/JazminCorAndes/solventa-web-pf2/commit/bd327510c57402acac6379c9377d555447ff80f5) | mismo SHA | 08/11/2026 19:25 |
| Android | [`6ca9d4f`](https://github.com/JUANES545/solventa-app-pf2/commit/6ca9d4f79d2aea65a759616b92109c101f64ca8d) | [`9731d03`](https://github.com/JUANES545/solventa-app-pf2/commit/9731d03a8e594702120b3d54fbd49beb117ce4ab) · [PR #62](https://github.com/JUANES545/solventa-app-pf2/pull/62) | 08/11/2026 13:33 |
| Backend | [`ef6394f`](https://github.com/Migue765/backend-solventa/commit/ef6394f945df5ceb97392367d23bc9536f23e9f7) | [`7e579b2`](https://github.com/Migue765/backend-solventa/commit/7e579b2e454f64cbff1ed562674b47e24ad6f84a) · [PR #89](https://github.com/Migue765/backend-solventa/pull/89) | 08/11/2026 15:09 |

Esta página muestra un corte fechado. Los cambios posteriores requieren otra medición antes de reemplazar estas cifras.
