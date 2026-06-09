# 03. PlanificaciÃ³n de Despliegue del Sistema

El siguiente cronograma define las etapas de instalaciÃ³n del servidor para la puesta en marcha de la presencia web corporativa, incluyendo el nuevo requisito del balanceador.

```mermaid
gantt
    title PlanificaciÃ³n del Despliegue LAMP + HAProxy
    dateFormat  YYYY-MM-DD
    section Fase AnalÃ­tica
    AnÃ¡lisis de Requisitos   :active, des1, 2026-06-01, 4d
    DiseÃ±o de Arquitectura   : des2, after des1, 3d
    section InstalaciÃ³n de Base
    InstalaciÃ³n de S.O.      : inst1, after des2, 2d
    Aprovisionamiento LAMP   : inst2, after inst1, 5d
    Cortafuegos y SSH        : inst3, after inst2, 2d
    section IncorporaciÃ³n HAProxy
    Despliegue de HAProxy    : haproxy1, after inst3, 3d
    ConfiguraciÃ³n de SSL     : haproxy2, after haproxy1, 2d
```
