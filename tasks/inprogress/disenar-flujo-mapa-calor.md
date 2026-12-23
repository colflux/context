# Diseñar flujo de visualización por mapa de calor (heatmap)

**Estado:** en curso
**Creada:** 2026-12-20
**A cargo:** Viviana
**Sesión de Claude Code:** <pendiente — completar con el link de la sesión que retome esta tarea>

## Objetivo

Definir cómo sería el flujo de una visualización tipo mapa de calor (heatmap)
dentro del geoportal de Colflux: qué variable(s) se representan, a qué
granularidad geográfica, con qué interacción (filtros, tendencia temporal) y
qué cambios implica en backend y frontend.

## Contexto

Corresponde a [F05 — Mapa de calor por
zonas](../../docs/requisitos/funcionalidades/geoportal/f05-mapa-calor-zonas/index.md)
del catálogo de requisitos (categoría Geoportal), que quedó con una pregunta
abierta sin resolver: ¿granularidad mínima (vereda para todas las zonas, o
solo para las priorizadas)?

El contenido sustancioso del diseño (diseño técnico, investigación,
resultados) vive en la carpeta de F05, no en esta tarea — acá solo se
registra avance/bloqueos. Ver:
- [Diseño técnico](../../docs/requisitos/funcionalidades/geoportal/f05-mapa-calor-zonas/diseno-tecnico.md)
- [Investigación de granularidad (S2/H3)](../../docs/requisitos/funcionalidades/geoportal/f05-mapa-calor-zonas/investigacion-granularidad.md)
- [Resultados](../../docs/requisitos/funcionalidades/geoportal/f05-mapa-calor-zonas/resultados.md)

**Decisiones ya tomadas (2026-12-20):**
- Variable de la primera versión: solo emisiones de CO2 (sin cruce con
  variables ambientales todavía).
- Granularidad: no se ata a vereda. El dato geométrico real más fino ya es
  el punto exacto (lat/long) de cada sitio — vereda es solo metadata de
  filtrado, no la unidad mínima. El heatmap se construye sobre esos puntos.
- Se descarta el concepto de "zonas priorizadas" para esta versión.
- Queda como alternativa a futuro (si el punto-a-punto resulta disperso)
  usar una grilla uniforme tipo H3/S2 — la tecnología que usa Niantic
  (Pokémon Go) para dividir el mapa en microzonas — en vez de vereda.

Estado actual relevado (ver también
[F01](../../docs/requisitos/funcionalidades/geoportal/f01-mapa-carbono-nacional.md)):

- **No existe heatmap real** ni en frontend ni en backend. La única mención
  es un comentario docstring en `backend/app/api/geo/views.py:504`.
- El mapa interactivo actual (`frontend/src/components/map/GeoMap.tsx`,
  montado en `frontend/src/pages/MapaInteractivo.tsx`) usa MapLibre GL y
  soporta 2 visualizaciones: puntos/markers (`GeoMap.tsx:352-409`) y
  choropleth por polígonos (`GeoMap.tsx:261-283`), con drill-down
  departamento → municipio → vereda → sitio.
- El backend ya sirve GeoJSON a 5 niveles geográficos (sitio, vereda,
  municipio, departamento, región) vía `sitios_geojson` y
  `resumen_geografico` (`backend/app/api/geo/views.py:113-317` y `496-685`).
- Hay series temporales/tendencias ya construidas: `series_co2`
  (`views.py:321-431`) y `tendencia_instalacion` (`views.py:813-862`,
  agregado mensual/anual) — reutilizables para la tendencia temporal
  seleccionable que pide el objetivo de F05.
- **No existe** el cruce con variables ambientales (lluvia/temperatura) —
  esos filtros no están implementados (ver F04, filtros geoespaciales).
- **No existe** el concepto de "zonas priorizadas" vs. todas las zonas en
  ningún lado del backend.

Esta tarea es de **diseño**, no de implementación: el resultado esperado es
una decisión de flujo/alcance documentada, no código.

## Plan

- [x] Definir qué variable(s) se visualizan en el heatmap → CO2 solo, para
      la primera versión
- [x] Definir la granularidad mínima → punto exacto del sitio, no vereda
      (ver [investigación](../../docs/requisitos/funcionalidades/geoportal/f05-mapa-calor-zonas/investigacion-granularidad.md));
      se descarta "zonas priorizadas"
- [ ] Definir si la tendencia temporal es un control (slider/selector de
      fecha) sobre el mismo mapa o una vista aparte
- [ ] Definir el campo de "peso" del heatmap (última lectura, promedio en
      rango filtrado, etc.) — ver
      [diseño técnico](../../docs/requisitos/funcionalidades/geoportal/f05-mapa-calor-zonas/diseno-tecnico.md)
- [ ] Evaluar si conviene sumar ya una grilla H3 como alternativa al
      punto-a-punto, o dejarlo para cuando haya más densidad de sitios
- [ ] Cerrar el diseño técnico (`diseno-tecnico.md`) y mover esta tarea a
      `tasks/done/`
- [ ] (Si se decide avanzar a implementación) Crear tarea(s) separadas en
      `tasks/backlog/` o `tasks/inprogress/` para backend y frontend

## Entregables

- [Presentación HTML de F05](../../docs/requisitos/funcionalidades/geoportal/f05-mapa-calor-zonas/presentacion.html) (en qué consiste / diseño técnico / plan de investigación / resultados)
- [Diseño técnico F05](../../docs/requisitos/funcionalidades/geoportal/f05-mapa-calor-zonas/diseno-tecnico.md) (en curso)
- [Investigación de granularidad (S2/H3)](../../docs/requisitos/funcionalidades/geoportal/f05-mapa-calor-zonas/investigacion-granularidad.md)
- [Resultados](../../docs/requisitos/funcionalidades/geoportal/f05-mapa-calor-zonas/resultados.md) (pendiente)

## Referencias

- [F05 — Mapa de calor por zonas](../../docs/requisitos/funcionalidades/geoportal/f05-mapa-calor-zonas/index.md)
- [F01 — Mapa de carbono nacional interactivo](../../docs/requisitos/funcionalidades/geoportal/f01-mapa-carbono-nacional.md)
- `frontend/src/components/map/GeoMap.tsx`, `frontend/src/pages/MapaInteractivo.tsx`
- `backend/app/api/geo/views.py` (`sitios_geojson`, `resumen_geografico`, `series_co2`, `tendencia_instalacion`)

## Historial

| Fecha | Descripción |
|---|---|
| 2026-12-20 | Se crea la tarea para diseñar el flujo del mapa de calor (F05), partiendo del relevamiento ya hecho en el catálogo de requisitos. Falta definir variables, granularidad y si se cruza con datos ambientales antes de pasar a implementación. |
| 2026-12-20 | Se decide: variable = solo CO2, granularidad = punto exacto del sitio (no vereda), se descarta "zonas priorizadas". Se convierte `f05-mapa-calor-zonas.md` en carpeta con `index.md`, `diseno-tecnico.md`, `investigacion-granularidad.md` (alternativa H3/S2 como grilla de microzonas) y `resultados.md`. Queda pendiente definir peso del heatmap, manejo de tendencia temporal y si se justifica ya una grilla H3. |
