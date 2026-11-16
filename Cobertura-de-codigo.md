# Cobertura de código

**Corte:** 9 al 15 de noviembre de 2026, Colombia (UTC-5).
**Origen:** mediciones locales de cobertura de Web, Android y Backend.

![Cobertura de líneas de Web, Android y Backend](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.png?corte=2026-11-15-local)

[Descargar PNG](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/cobertura-codigo.png?corte=2026-11-15-local) · [Datos del corte](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/mediciones.json?corte=2026-11-15-local)

[Consultar reporte completo por archivo (PDF, 26 páginas)](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/Reporte-cobertura-por-archivo-Solventa-20261115.pdf)

| Repositorio | Líneas cubiertas / medidas | Líneas | Ramas | Pruebas correctas / fallidas / omitidas |
| --- | ---: | ---: | ---: | ---: |
| Web | 6,510 / 7,074 | **92,03 %** | 87,98 % | 1443 / 0 / 0 |
| Android | 6,105 / 6,766 | **90,23 %** | 77,03 % | 533 / 0 / 1 |
| Backend | 11,814 / 13,377 | **88,32 %** | 68,40 % | 2050 / 0 / 3 |

## Alcance

La referencia es **80 %**. Calculamos líneas o ramas cubiertas / medidas por repositorio. En Backend sumamos contadores de módulos disjuntos.

- **Web:** pruebas unitarias con Angular/Vitest V8.
- **Android:** pruebas unitarias JVM con JaCoCo y clases debug transformadas por Hilt.
- **Backend:** scripts Python y nueve servicios medidos con coverage.py.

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

Conservamos los cortes anteriores en el historial de esta wiki.
