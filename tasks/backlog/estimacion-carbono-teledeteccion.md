# Validar estimación de carbono por teledetección (imágenes satelitales)

**Estado:** pendiente
**Creada:** 2026-12-30
**A cargo:** Viviana
**Sesión de Claude Code:** <pendiente — completar con el link de la sesión que retome esta tarea>

## Objetivo

Validar con el equipo científico de Colflux si hay un caso de uso real para usar
imágenes satelitales (ópticas o radar) para **inferir/extrapolar carbono** a escala de
paisaje, calibrando un modelo con los datos de campo que ya se recolectan (biomasa, COS,
flujos). Si hay interés real, definir qué método y qué pipeline haría falta. Si no lo
hay, documentar que la idea quedó evaluada y descartada (o pospuesta) para no reabrirla
sin contexto nuevo.

## Contexto

Surge de una pregunta directa sobre si "agregar datos raster" es una funcionalidad real
de la plataforma — hoy no lo es (ver
[disenar-modulo-visualizacion-raster.md](../inprogress/disenar-modulo-visualizacion-raster.md)).
Esa tarea de diseño está enfocada en **cómo visualizar** un raster ya existente (tipos de
archivo, almacenamiento, servido en `GeoMap.tsx`) — **no** en de dónde saldría el dato ni
qué valor científico aportaría. Esta tarea es la contraparte: el problema de **inferencia
científica**, no de visualización.

Colflux mide carbono hoy con tres métodos 100% de campo/in-situ (ver
[¿Cómo se mide el carbono?](../../docs/conocimiento/como-se-mide-el-carbono.md)):

- **Biomasa** — parcelas puntuales, ecuaciones alométricas (Chave, Álvarez) con
  DAP/altura/densidad medidos a mano.
- **COS** — núcleos de suelo con barreno, puntuales.
- **Flujos** — cámaras de gases y torres eddy covariance, puntuales/continuos pero
  acotados al sitio de la torre/cámara.

Ninguno de los tres escala a nivel de paisaje/país — son mediciones puntuales en sitios
específicos. La teledetección (satélite) es un método científico establecido para
**extrapolar** esos valores puntuales a un área mayor, no para medir carbono
directamente:

- **Índices espectrales ópticos (NDVI/EVI, Sentinel-2/Landsat)** — correlacionan con
  biomasa/vigor de vegetación; se calibran con un modelo de regresión/ML contra las
  parcelas de biomasa ya medidas en campo. Se saturan en biomasa alta (bosques densos).
- **SAR (radar, Sentinel-1/ALOS PALSAR)** — sensible a estructura/humedad, mejor que
  óptico en biomasa alta.
- **LiDAR / GEDI (NASA)** — altura de dosel directa, más preciso pero menor
  cobertura/resolución temporal.
- Para **COS/humedales**, el aporte de satélite sería indirecto: delimitar
  extensión/tipo de cobertura para saber a cuánta área aplica cada tasa medida en campo,
  no "ver" el carbono del suelo.

El único antecedente en el catálogo de funcionalidades es
[F02 — Sistema de capas activables](../../docs/requisitos/funcionalidades/geoportal/f02-sistema-capas-activables.md),
que menciona "imágenes satelitales" como idea de capa visual — explícitamente documentado
ahí como **sin backend, sin caso de uso, sin Earth Engine**: es una idea suelta, no un
requisito justificado. No hay ninguna otra mención de teledetección/NDVI/SAR/LiDAR/GEDI en
`docs/roadmap/`, `docs/arquitectura/` ni en ninguna tarea existente (`tasks/`).

## Plan

- [ ] Preguntar al equipo científico (Martín/otros de OE2) si existe interés real en
      estimar carbono por teledetección, y para qué (¿escalar biomasa de páramos a nivel
      nacional? ¿delimitar cobertura de humedales? ¿otro caso de uso?)
- [ ] Si hay interés: identificar qué dataset satelital calza con el caso de uso
      (Sentinel-2/Landsat para NDVI, Sentinel-1 para SAR, GEDI para altura de dosel) y
      qué datos de campo existentes servirían de calibración/ground truth
- [ ] Definir dónde correría el modelo de inferencia (Google Earth Engine, pipeline
      propio del backend, notebook aparte) — esto es trabajo distinto al de
      `disenar-modulo-visualizacion-raster.md`, que solo cubre la visualización del
      resultado una vez generado
- [ ] Si no hay interés o no es prioridad ahora: documentar la decisión acá y cerrar sin
      pasar a `disenar-modulo-visualizacion-raster.md` con este enfoque

## Entregables

(Pendiente — depende de la respuesta del equipo científico.)

## Referencias

- [¿Cómo se mide el carbono?](../../docs/conocimiento/como-se-mide-el-carbono.md)
- [disenar-modulo-visualizacion-raster.md](../inprogress/disenar-modulo-visualizacion-raster.md) (tarea hermana — visualización de un raster ya existente, no su origen/inferencia)
- [F02 — Sistema de capas activables](../../docs/requisitos/funcionalidades/geoportal/f02-sistema-capas-activables.md) (único antecedente, sin caso de uso justificado)

## Historial

| Fecha | Descripción |
|---|---|
| 2026-12-30 | Se crea la tarea a partir de una pregunta sobre si tiene sentido/valor incorporar inferencia de carbono por teledetección. Pendiente validar con el equipo científico si hay caso de uso real antes de diseñar cualquier pipeline. |
