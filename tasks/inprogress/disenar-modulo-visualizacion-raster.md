# Diseñar módulo de visualización de datos tipo raster

**Estado:** en curso
**Creada:** 2026-12-20
**A cargo:** Viviana
**Sesión de Claude Code:** <pendiente — completar con el link de la sesión que retome esta tarea>

## Objetivo

Diseñar un plan para el módulo de visualización de datos raster (imágenes
satelitales, mapas interpolados, GeoTIFF u otro producto ráster): qué tipos
de dato se van a poder subir, cómo se van a visualizar en el geoportal y qué
hace falta para que esa visualización sea performante (no se queden datasets
pesados sin optimizar).

## Contexto

Relevamiento hecho en esta sesión — **no existe nada de raster hoy** en la
plataforma:

- `FuenteDatos.TIPO_CHOICES` (`backend/app/models/datos.py:165-173`) solo
  reconoce `excel`, `csv`, `shapefile`, `geojson`, `api`, `base_de_datos`,
  `otro`. No hay tipo raster/GeoTIFF.
- [F18 — Exportación en formatos
  diferenciados](../../docs/requisitos/funcionalidades/carbono-y-estimaciones/f18-exportacion-formatos-diferenciados.md)
  menciona GeoTIFF solo como formato de **salida/exportación** deseado, no
  como dato de **entrada** a visualizar — es un requisito distinto.
- El mapa interactivo actual (`frontend/src/components/map/GeoMap.tsx`,
  MapLibre GL) solo maneja capas vectoriales: puntos/markers y choropleth por
  polígonos (ver
  [F01](../../docs/requisitos/funcionalidades/geoportal/f01-mapa-carbono-nacional.md)).
  No tiene soporte de capas ráster (XYZ tiles, WMS, COG).
- Ya existe otra tarea de diseño de visualización en curso,
  [disenar-flujo-mapa-calor.md](disenar-flujo-mapa-calor.md) (heatmap F05),
  pero es un enfoque **vectorial** (agregación de puntos/zonas), no ráster —
  son dos problemas distintos que conviene no mezclar, aunque ambos tocan
  `GeoMap.tsx`.
- No hay ninguna mención de raster/GeoTIFF/COG/tiles/WMS en
  `docs/roadmap/` ni en `docs/arquitectura/modelo-datos.md`: este módulo no
  estaba priorizado ni documentado antes de esta tarea.

Esta tarea es de **diseño/validación**, no de implementación: el resultado
esperado es un plan documentado de qué se puede subir, cómo visualizarlo y
qué se necesita para que sea óptimo, no código.

## Plan

- [ ] Relevar qué datos ráster existen o se esperan recibir en el proyecto
      (¿imágenes satelitales Sentinel/Landsat, modelos de interpolación de
      carbono, ortofotos de dron, mapas de cobertura?) — de dónde salen y
      quién los produce
- [ ] Definir formatos de entrada soportados (GeoTIFF, COG, NetCDF, otros) y
      si se necesita conversión/normalización al momento de la carga
- [ ] Definir dónde y cómo se almacenan (filesystem, S3/object storage,
      base de datos con PostGIS raster) — el backend usa PostGIS, evaluar si
      conviene usar su soporte raster nativo o un tile server aparte
- [ ] Definir cómo se sirven para visualización óptima: tiles pre-generados
      (XYZ/TMS), Cloud-Optimized GeoTIFF (COG) servido directo, o WMS/WMTS —
      comparar costo de implementación vs. rendimiento esperado con el
      tamaño real de los datasets
- [ ] Definir cómo se integra la capa ráster en `GeoMap.tsx` (MapLibre GL ya
      soporta fuentes `raster`/`raster-dem` nativamente) y si convive con
      las capas vectoriales existentes (choropleth, puntos) o es una vista
      aparte
- [ ] Definir el flujo de carga: ¿se sube por `FuenteDatos` (requeriría
      agregar tipo `raster`/`geotiff` a `TIPO_CHOICES`) o es un módulo de
      carga separado dado el tamaño típico de estos archivos?
- [ ] Definir controles de rendimiento: límites de tamaño de archivo,
      generación de overviews/pirámides, caché de tiles, compresión
- [ ] Dejar la decisión de alcance y arquitectura documentada en
      `docs/arquitectura/` (nuevo archivo o sección en `modelo-datos.md`) y,
      si corresponde, agregar la funcionalidad al catálogo en
      `docs/requisitos/funcionalidades/`
- [ ] (Si se decide avanzar a implementación) Crear tarea(s) separadas en
      `tasks/backlog/` para backend (carga/almacenamiento/servido) y
      frontend (capa en `GeoMap.tsx`)

## Entregables

(Pendiente — se completará con el documento de diseño/decisión de arquitectura.)

## Referencias

- [estimacion-carbono-teledeteccion.md](../backlog/estimacion-carbono-teledeteccion.md) (tarea hermana — de dónde saldría un raster y qué valor científico aportaría; esta tarea solo cubre cómo visualizarlo una vez que exista)
- [F18 — Exportación en formatos diferenciados](../../docs/requisitos/funcionalidades/carbono-y-estimaciones/f18-exportacion-formatos-diferenciados.md) (menciona GeoTIFF como formato de salida, no de entrada)
- [F01 — Mapa de carbono nacional interactivo](../../docs/requisitos/funcionalidades/geoportal/f01-mapa-carbono-nacional.md)
- [disenar-flujo-mapa-calor.md](disenar-flujo-mapa-calor.md) (tarea hermana de diseño de visualización, enfoque vectorial/heatmap)
- `backend/app/models/datos.py:165-173` (`FuenteDatos.TIPO_CHOICES`, sin tipo raster hoy)
- `frontend/src/components/map/GeoMap.tsx`, `frontend/src/pages/MapaInteractivo.tsx`

## Historial

| Fecha | Descripción |
|---|---|
| 2026-12-20 | Se crea la tarea de diseño del módulo de visualización raster. Relevamiento inicial confirma que no existe nada de raster en el repo (ni en modelos, ni en frontend, ni en roadmap/arquitectura) — falta definir fuentes de datos esperadas, formato de almacenamiento/servido y cómo se integra con `GeoMap.tsx` antes de pasar a implementación. |
