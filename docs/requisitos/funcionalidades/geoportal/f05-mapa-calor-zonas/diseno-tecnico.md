# F05 — Diseño técnico

**Estado:** borrador — en diseño, no implementado
**Última actualización:** 2026-12-20

## Alcance de la primera versión

- **Variable:** solo emisiones de CO2 (datos ya existentes vía `series_co2` /
  `sitios_geojson`). El cruce con variables ambientales (lluvia/temperatura,
  que depende de [F04](../f04-filtros-geoespaciales-busqueda.md)) queda para
  una iteración posterior.
- **Granularidad:** no se agrega por unidad administrativa (vereda). El
  heatmap se construye sobre el **punto exacto** de cada sitio/torre
  (`sitio.latitud`, `sitio.longitud`), igual que ya hace `sitios_geojson`
  (`backend/app/api/geo/views.py:212-221`). Ver
  [investigación de granularidad](investigacion-granularidad.md) para la
  alternativa de grilla (H3/S2) si el punto-a-punto resulta "ruidoso" con
  pocos sitios.
- **Zonas priorizadas:** se descarta ese concepto para esta versión — no
  existe hoy en el modelo y no es necesario si el heatmap trabaja sobre
  puntos exactos en vez de polígonos administrativos.
- **Tendencia temporal:** pendiente de definir si es un control (slider de
  fecha) sobre el mismo mapa o una vista aparte — reutilizaría
  `tendencia_instalacion` (`views.py:813-862`, agregado mensual/anual).

## Frontend

- MapLibre GL ya está integrado (`frontend/src/components/map/GeoMap.tsx`,
  montado en `frontend/src/pages/MapaInteractivo.tsx`), con capas de puntos
  (`GeoMap.tsx:352-409`) y choropleth (`GeoMap.tsx:261-283`).
- MapLibre trae un tipo de capa `heatmap` nativo que toma GeoJSON de puntos
  con una propiedad de peso (ej. valor de CO2) — no requiere backend nuevo
  si `sitios_geojson` ya expone el valor a usar como peso.
- Falta: agregar la capa `heatmap` como una tercera opción visual (hoy solo
  hay puntos y choropleth), con su control de radio/intensidad.

## Backend

- No haría falta un endpoint nuevo si se usa punto-a-punto: `sitios_geojson`
  ya trae `geometry.Point` + resumen de CO2 por sitio. Habría que confirmar
  que el campo de "peso" para el heatmap (ej. última lectura de CO2, o
  promedio en el rango de fechas) ya está en la respuesta o agregarlo.
- Si se decide ir a grilla H3/S2 (ver investigación), sí haría falta lógica
  nueva de agregación por celda — ver ese documento para el costo estimado.

## Pendiente de definir

- [ ] ¿El peso del heatmap es la última lectura, un promedio en el rango de
      fechas filtrado, o algo más?
- [ ] ¿La tendencia temporal es un slider sobre el heatmap o una vista aparte?
- [ ] ¿Vale la pena grilla H3/S2 ya en esta primera versión, o se deja para
      cuando haya más densidad de sitios? (ver
      [investigación de granularidad](investigacion-granularidad.md))
