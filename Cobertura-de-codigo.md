# Cobertura de código

**Informe al 22 de noviembre de 2026** · Colombia (UTC-5).

Las tres últimas mediciones de cobertura de líneas superan la referencia del 80 %. Android incorpora la medición de Jenkins del 21 de noviembre. Web y Backend conservan las cifras del corte del 15.

![Última cobertura de líneas por componente al 22 de noviembre](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/Solventa-Grafica-cobertura-al-22-noviembre-2026.png)

[Reporte por archivo (PDF, 28 páginas)](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/Reporte-cobertura-por-archivo-Solventa-20261122.pdf) · [Descargar gráfica (PNG)](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/Solventa-Grafica-cobertura-al-22-noviembre-2026.png)

| Componente | Medición | Líneas cubiertas / medidas | Líneas | Ramas | Revisión medida |
| --- | --- | ---: | ---: | ---: | --- |
| Web | Corte del 15 de noviembre | 6.510 / 7.074 | **92,03 %** | 87,98 % | [`e8b0a90`](https://github.com/JazminCorAndes/solventa-web-pf2/commit/e8b0a90d73889395fabdcdb2b3cf534cfd49cf19) |
| Android | 21 de noviembre, Jenkins | 6.698 / 7.379 | **90,77 %** | 77,86 % | [`d5615f1`](https://github.com/JUANES545/solventa-app-pf2/commit/d5615f13f2e9efaafd86fa15f902a19fec4c67b4) |
| Backend | Corte del 15 de noviembre | 11.814 / 13.377 | **88,32 %** | 68,40 % | [`2406ee8`](https://github.com/Migue765/backend-solventa/commit/2406ee8711bb6331076379e13800c9ed232d8d32) |

La cobertura de ramas supera el 80 % en Web. Android y Backend quedan por debajo de esa referencia. El PDF incluye la fecha de cada tabla y el desglose de las 105 fuentes de Android. El [resultado de cobertura del PR #74](https://github.com/JUANES545/solventa-app-pf2/runs/136936368818) está disponible en GitHub.

## Backend por módulo · corte del 15 de noviembre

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

**Corte anterior:** [reporte por archivo del 15 de noviembre](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/Reporte-cobertura-por-archivo-Solventa-20261115.pdf) · [datos de esa medición](https://raw.githubusercontent.com/wiki/Migue765/backend-solventa/assets/cobertura/mediciones.json?corte=2026-11-15-local).
