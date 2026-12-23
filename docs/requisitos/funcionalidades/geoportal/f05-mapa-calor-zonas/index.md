# F05 — Mapa de calor por zonas

**Categoría:** Geoportal

## Objetivo

Visualizar emisiones cruzando variables ambientales, con tendencia temporal
seleccionable.

## Contexto

El catálogo original dejó pendiente: ¿granularidad mínima (vereda para todas las zonas
o solo priorizadas)?

Resuelto en diseño (2026-12-20): la primera versión se limita a **emisiones de CO2**
(sin cruce con variables ambientales todavía) y la granularidad **no se ata a vereda**
— el dato geométrico real más fino ya es el punto exacto (lat/long) de cada sitio/torre
(`sitio.latitud`, `sitio.longitud` en `views.py`). Vereda es solo metadata de
filtrado/agrupación, no la unidad mínima de geometría. Detalle en
[diseño técnico](diseno-tecnico.md) e [investigación de granularidad](investigacion-granularidad.md).

## Qué hay

Series temporales y tendencias existen: `series_co2` (`app/api/geo/views.py:321-431`) y
`tendencia_instalacion` (`views.py:813-862`, agregado mensual/anual). La granularidad
hasta nivel vereda está soportada en el backend (`views.py:516-519`), y el dato punto a
punto (lat/long por sitio) ya se sirve en `sitios_geojson` (`views.py:212-221`).

## Qué hace falta

No hay heatmap real (ni en frontend ni backend). No se cruzan variables ambientales
(lluvia/temperatura) con emisiones — esos filtros no existen (ver
[F04](../f04-filtros-geoespaciales-busqueda.md)). No existe el concepto de "zonas
priorizadas" vs. todas las zonas (sin resultados al buscar "prioritaria" en todo el
backend) — para la primera versión, se descarta ese concepto (ver
[diseño técnico](diseno-tecnico.md)).

## Documentos de esta funcionalidad

- [Presentación (HTML)](presentacion.html) — resumen navegable de las 4 secciones de abajo
- [Diseño técnico](diseno-tecnico.md)
- [Investigación de granularidad (S2/H3)](investigacion-granularidad.md)
- [Resultados](resultados.md)
