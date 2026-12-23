# F05 — Investigación: granularidad geográfica del heatmap

**Estado:** investigación inicial, sin decisión final de implementación
**Última actualización:** 2026-12-20

## Pregunta original

La granularidad mínima soportada administrativamente en el backend es
"vereda" (`backend/app/api/geo/views.py:516-519`), pero se consideró
demasiado amplia para un heatmap real — varias veredas pueden ser grandes
respecto a la densidad real de sitios de monitoreo.

## Hallazgo: el dato ya es más fino que vereda

Revisando `sitios_geojson` (`views.py:212-221`), cada `Sitio` ya tiene
coordenadas exactas:

```python
"geometry": {
    "type": "Point",
    "coordinates": [float(sitio.longitud), float(sitio.latitud)],
},
```

"Vereda" es metadata de filtrado/agrupación (`sitio.vereda.nombre`), no la
unidad geométrica mínima real. Un heatmap puede construirse directamente
sobre estos puntos, sin pasar por ninguna unidad administrativa.

## Tecnologías de grilla geográfica (referencia: Pokémon Go / Niantic)

Niantic (Pokémon Go, Ingress) divide el mundo en celdas uniformes para
ubicar spawns/pokestops, usando **S2 Geometry** (Google). Esto es relevante
acá como alternativa a "punto exacto" si en el futuro se necesita agregar
densidad en vez de graficar cada sitio individualmente.

| | **S2 (Google)** | **H3 (Uber)** |
|---|---|---|
| Forma de celda | Cuadrangular (proyección de cubo) | Hexagonal |
| Jerarquía | Niveles 0-30, cada uno subdivide en 4 | Resoluciones 0-15, tamaño fijo por nivel |
| Ventaja para heatmap | — | Todos los vecinos de una celda están a la misma distancia (mejor para suavizado visual que una grilla cuadrada, donde la diagonal pesa distinto) |
| Soporte en Postgres/PostGIS | Librerías de terceros | `h3-pg` (extensión), o cálculo en Python con la librería `h3` a partir de lat/long |
| Uso real | Niantic (spawns, pokestops) | Uber (zonas de tarifa dinámica), muy usado en analítica geoespacial |

## Tres opciones de granularidad para el heatmap

1. **Punto exacto del sitio** (sin agregar) — más fiel a los datos reales,
   pero puede verse "ruidoso"/disperso si hay pocos sitios por zona.
   **Elegida para la primera versión** (ver [diseño técnico](diseno-tecnico.md)).
2. **Grilla H3 de tamaño fijo** (ej. celdas de ~1 km²) — microzonas uniformes
   e independientes de la jerarquía administrativa. Resuelve el problema de
   "vereda es muy grande" sin inventar el concepto de zona priorizada.
   Requiere lógica de agregación nueva en el backend.
3. **Polígono administrativo** (vereda/municipio/etc.) — lo que ya existe
   hoy para el choropleth (`resumen_geografico`), reutilizable pero con el
   problema original de tamaño irregular/demasiado amplio para algunas zonas.

## Pendiente si se avanza a grilla (opción 2)

- [ ] Estimar esfuerzo de integrar `h3-pg` o la librería `h3` de Python en
      el backend actual (PostGIS ya está en uso).
- [ ] Definir resolución/nivel de celda adecuado para la densidad real de
      sitios de Colflux (páramos, humedales, sabanas — no urbano).
- [ ] Evaluar si esto se necesita ya, o solo cuando la cantidad de sitios
      crezca lo suficiente para que el punto-a-punto deje de ser legible.
