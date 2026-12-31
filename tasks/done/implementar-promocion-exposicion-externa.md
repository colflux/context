# Implementar la promoción de ExposicionExterna (distancias a fuentes externas de disturbio)

**Estado:** resuelto
**Creada:** 2026-12-23
**A cargo:** Viviana
**Sesión de Claude Code:** (completar con el link de esta sesión)

## Objetivo

Las columnas `distancia_drenaje`/`distancia_fuego`/`distancia_pastoreo`/
`distancia_cultivo` de la plantilla de Flujos Metadato (→
`ExposicionExterna.distancia_m`, una por `FuenteExterna`) nunca generan datos
reales: el pipeline de promoción bronce (`_procesar_filas` en
`backend/app/api/etl/views.py`) no tiene una función dedicada para este
modelo, a diferencia de `CoberturaManual`/`DisturbioManual` (que sí tienen
`_procesar_fila_cobertura`/`_procesar_fila_disturbio`). El comentario
explícito en el código (`app/api/etl/views.py`, alrededor de la línea 156)
ya lo marca: "`FuenteExterna`/`ExposicionExterna` se excluyen... el wizard
todavía no tiene su propio `_procesar_fila_*`".

Hoy estas 4 columnas quedan "SIN MAPEAR" con el selector manual en la vista
tipo Excel, y aunque se mapearan a mano no promoverían nada.

## Contexto

Surge de la sesión 2026-12-23 corrigiendo la carga 395 (ver
[`rediseno-carga-flujos-co2-staging-bronce.md`](rediseno-carga-flujos-co2-staging-bronce.md),
entrada de esa fecha), donde se resolvió el caso análogo de
`CoberturaManual.porcentaje` (`porc_cobertura_vegetal_primaria/secundaria/
terciaria`, distinguidas por el campo nuevo `MapeoColumna.orden_dominancia`)
pero se dejó explícitamente fuera de alcance el caso de `ExposicionExterna`
por ser una pieza de pipeline nueva, no un fix.

### Modelo relevante (`backend/app/models/cobertura.py`)

```python
class FuenteExterna(TimestampedModel):
    """Catálogo de fuentes externas de disturbio (fuego, pastoreo, cultivo, drenaje)..."""
    nombre = models.CharField("nombre", max_length=40, unique=True)

class ExposicionExterna(TimestampedModel):
    unidad_muestreo = models.ForeignKey("app.UnidadMuestreo", on_delete=models.CASCADE, related_name="exposiciones_externas")
    fuente = models.ForeignKey(FuenteExterna, on_delete=models.PROTECT, related_name="exposiciones")
    distancia_m = models.DecimalField("distancia (m)", max_digits=10, decimal_places=2, null=True, blank=True)

    class Meta:
        constraints = [models.UniqueConstraint(fields=["unidad_muestreo", "fuente"], name="exposicion_externa_unica_por_unidad_fuente")]
```

Mismo patrón estructural que `CoberturaManual`/`DisturbioManual`: una fila
de origen puede traer varias columnas (`distancia_drenaje`, `distancia_fuego`,
etc.), cada una se vuelve su propia fila de `ExposicionExterna`, todas
ligadas a la `UnidadMuestreo` de esa misma fila del archivo — no se mapea
`unidad_muestreo` manualmente, mismo criterio que
`CoberturaManual.unidad_muestreo`.

`_COLUMNAS_PIVOTE_METADATO_GEI` (`backend/app/api/etl/views.py`) ya define
las 4 columnas con su `clave` (`ExposicionExterna.distancia_m__drenaje`,
`__fuego`, `__pastoreo`, `__cultivo`) — el sufijo después de `__` identifica
la `FuenteExterna` igual que ya se usa para `tipo_cobertura`/
`orden_dominancia` (ver `_tipo_cobertura_id_desde_clave`/
`_orden_dominancia_desde_clave`, mismo archivo).

## Plan

- [x] Agregar `MapeoColumna.fuente_externa` (FK a `FuenteExterna`, nullable,
      mismo criterio que `tipo_cobertura`) + migración (`0140_mapeocolumna_fuente_externa`).
- [x] Sembrar el catálogo `FuenteExterna` con "drenaje"/"fuego"/"pastoreo"/
      "cultivo" si no existe ya — ya estaba sembrado (Cultivo/Drenaje/Fuego/Pastoreo), no hizo falta tocarlo.
- [x] Escribir `_procesar_fila_exposicion` (calco de
      `_procesar_fila_cobertura`/`_procesar_fila_disturbio`): por cada
      `MapeoColumna` con `campo_destino="distancia_m"`, resuelve/crea su
      propia fila de `ExposicionExterna` para la `UnidadMuestreo` de esa
      fila, usando `mapeo.fuente_externa` fijo.
- [x] Wire-up en el dispatcher de `_procesar_filas` (`if modelo ==
      "ExposicionExterna": ...`, mismo lugar que el caso especial de
      `CoberturaManual`/`DisturbioManual`).
- [x] Extender `_sugerir_mapeos_columnas_bronce`/`_crear_mapeos_automaticos_bronce`
      para auto-resolver `fuente_externa` por sufijo de `clave` (nueva
      `_SUFIJO_FUENTE_EXTERNA`/`_fuente_externa_id_desde_clave`), igual que ya
      se hizo para `tipo_cobertura`/`orden_dominancia` (agregado
      `fuente_externa_id` al dedup key de `_crear_mapeos_automaticos_bronce`
      y al chequeo de "cubierta" de `listar_bronce`).
    - Confirmado: a diferencia de `tipo_cobertura`/`orden_dominancia`, el
      destino real (`modelo_destino`) para estas columnas en
      `_COLUMNAS_PIVOTE_METADATO_GEI` YA coincide con el modelo de promoción
      (`ExposicionExterna`) — no hizo falta ningún remapeo tipo
      `ValorClasificacionTipo` → `CoberturaManual`.
    - También se extendió el wizard manual (`mapeo_carga` GET/POST en
      `views.py`) con el mismo parámetro `fuente_externa`, simétrico a
      `orden_dominancia`.
- [x] Validación: `ExposicionExterna.distancia_m` sigue `null=True,
      blank=True` en el modelo, sin cambios — no bloquea la fila si falta
      (mismo criterio que ya traía el modelo, no se tocó
      `_campos_obligatorios_faltantes`).
- [x] Probado con datos sintéticos (UnidadMuestreo real existente + 2
      columnas fake "distancia_drenaje"/"distancia_fuego"): se crearon 2
      filas de `ExposicionExterna` con `fuente`/`distancia_m` correctos (pk
      1/2, Drenaje 120.5 / Fuego 80.0) y se borraron después
      (`ExposicionExterna.objects.filter(unidad_muestreo=...).delete()` —
      un intento de hacerlo con `transaction.savepoint_rollback` no
      funcionó porque el shell corre en autocommit, sin una `atomic()`
      externa; quedó anotado para no repetir el mismo error).
- [x] Re-aplicado a la carga 395: `_crear_mapeos_automaticos_bronce` pasó de
      40 a 44 mapeos en la hoja "Flujos Metadato" (las 4 columnas
      `distancia_drenaje/fuego/pastoreo/cultivo` con su `fuente_externa_id`
      correcto: Drenaje=4, Fuego=1, Pastoreo=2, Cultivo=3). Se corrió el
      pipeline completo (`_ejecutar_bronce_async(395)`): las 157 filas
      siguen `invalido`, pero ya NO por estas columnas -sin errores nuevos
      en `distancia_*`-, sino por los 3 bloqueos de datos genuinos que
      siguen pendientes (`microtopografia`, `pozo_nivel_freatico`,
      `estado_conservacion` — ver tarea madre).

## Entregables

- Migración `backend/app/migrations/0140_mapeocolumna_fuente_externa.py`
  (campo `MapeoColumna.fuente_externa`).
- `backend/app/api/etl/views.py`: `_procesar_fila_exposicion` (nueva),
  wire-up en `_procesar_filas`, `_SUFIJO_FUENTE_EXTERNA`/
  `_fuente_externa_id_desde_clave` (nuevas), extensión de
  `_sugerir_mapeos_columnas_bronce`/`_crear_mapeos_automaticos_bronce`/
  `listar_bronce`/`mapeo_carga` (GET y POST) para `fuente_externa`.
- Carga 395, hoja "Flujos Metadato": 44 mapeos (antes 40), las 4 columnas de
  distancia ya no muestran el selector manual.

## Referencias

- [`../inprogress/rediseno-carga-flujos-co2-staging-bronce.md`](../inprogress/rediseno-carga-flujos-co2-staging-bronce.md) — tarea madre, entrada 2026-12-23 documenta el caso análogo ya resuelto (`CoberturaManual.porcentaje`/`orden_dominancia`) y el estado completo de la carga 395.
- `backend/app/models/cobertura.py` — `CoberturaManual`, `DisturbioManual`, `FuenteExterna`, `ExposicionExterna`.
- `backend/app/api/etl/views.py` — `_procesar_fila_exposicion` (nueva), `_procesar_fila_cobertura`/`_procesar_fila_disturbio` (calco seguido), `_COLUMNAS_PIVOTE_METADATO_GEI` (claves ya definidas), `_tipo_cobertura_id_desde_clave`/`_orden_dominancia_desde_clave`/`_fuente_externa_id_desde_clave` (mismo patrón de resolución automática).

## Historial

| Fecha | Descripción |
|---|---|
| 2026-12-23 | Implementado completo: campo `MapeoColumna.fuente_externa` + migración, `_procesar_fila_exposicion`, wire-up en el dispatcher, auto-resolución por sufijo de columna, soporte en el wizard manual. Probado con datos sintéticos y re-aplicado a la carga 395 (40→44 mapeos). Quedan pendientes solo los 3 bloqueos de datos genuinos de la hoja (ver tarea madre), no relacionados con este fix. |
| 2026-12-23 | Se crea la tarea a partir de la sesión que corrigió el caso análogo de `CoberturaManual.porcentaje` (ver tarea madre) — el usuario pidió explícitamente dejar `ExposicionExterna` para después en vez de implementarlo en la misma sesión. |
