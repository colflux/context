# Artículo científico sobre la plataforma (OE2)

**Estado:** pendiente
**Creada:** 2026-12-20
**A cargo:** <por definir>
**Sesión de Claude Code:** <https://claude.ai/code/session_xxxxx>

## Objetivo

En la reunión del viernes 2026-12-18 se planteó que hay que producir un
artículo científico como parte de uno de los objetivos del proyecto Colflux.
Falta precisar en qué objetivo específico encaja (no hay todavía un documento
en `docs/institucional/` que liste los objetivos del proyecto marco con su
numeración OE1/OE2/OE3), pero por el contexto de este repo (documentación de
OE2, plataforma) probablemente el artículo sea sobre el componente de
plataforma: arquitectura, decisiones de diseño, o el modelo de datos/ETL
construido para monitoreo de carbono.

## Contexto

- Lo más cercano que ya existe en este repo sobre "publicación científica"
  son funcionalidades de la plataforma (no el artículo en sí):
  [F26 — espacio para papers/estudios](../../docs/requisitos/funcionalidades/wiki-y-conocimiento/f26-espacio-papers-estudios.md)
  y [F14 — validación por comité científico](../../docs/requisitos/funcionalidades/datos-y-carga/f14-validacion-comite-cientifico.md).
  Son funcionalidades para que la plataforma publique/valide papers de
  terceros, no el artículo que el equipo de plataforma tiene que escribir.
- No hay aún documentación de los objetivos específicos del proyecto marco
  (OE1/OE2/OE3) en `docs/institucional/` — sería útil crearla para ubicar
  este artículo dentro del objetivo correcto.

## Preguntas abiertas (para la próxima sesión o para preguntarle al equipo)

- ¿A qué objetivo específico del proyecto corresponde el artículo? ¿Hay un
  documento de la propuesta/proyecto marco que lo defina?
- ¿Tema/alcance: arquitectura de la plataforma, metodología de
  estimación de carbono, resultados preliminares de datos, o algo distinto?
- ¿Revista o evento objetivo? ¿Hay fecha límite de envío?
- ¿Quién lidera la redacción desde el equipo de plataforma? ¿Co-autoría con
  otras instituciones (Universidad del Rosario, Jardín Botánico, Universidad
  de Nariño, IDEAM)?

## Plan

- [ ] Ubicar el artículo dentro de los objetivos del proyecto (pedir el
      documento de propuesta/objetivos si existe).
- [ ] Definir alcance y enfoque del artículo (¿plataforma como herramienta
      metodológica? ¿resultados de datos?).
- [ ] Listar qué partes de este repo (`docs/arquitectura/`, `docs/conceptos/`,
      `docs/roadmap/`) sirven de insumo directo para la redacción.
- [ ] Definir revista/evento objetivo y su formato/plazos.
- [ ] Armar outline inicial.

## Candidatas a revista Q1 (investigación preliminar 2026-12-29, validada el
mismo día contra SCImago/Scopus)

Dos ángulos posibles según el enfoque que se termine de definir. **Validación:**
de las candidatas originales, dos quedan confirmadas como Q1 real, una baja a
Q2 (se saca de la lista Q1) y dos tienen matices por categoría — ver notas.

**Si el enfoque es la plataforma/infraestructura de datos abiertos**
(acceso libre y democrático a la información — eje de OE2):
- [Scientific Data](https://www.nature.com/sdata/) (Nature) — **Q1 confirmado**
  (SJR, varias categorías: Computer Science Applications, Information Systems,
  etc.), open access, especializada en describir datasets/infraestructuras de
  datos ambientales. APC ≈ USD 2.200–3.800 (estimaciones varían según fuente).
- [GigaScience](https://academic.oup.com/gigascience) — **Q1 confirmado** (SJR,
  categoría Health Informatics), open access, publica el paper ligado
  directamente a la base de datos/plataforma. APC ≈ USD 2.600–4.200.
- ~~Biodiversity Data Journal~~ — **descartada de la lista Q1**: al validar
  resultó **Q2** en Scopus (no Q1 como se había puesto inicialmente). Se deja
  como opción Q2 de respaldo si no se consigue Q1: open access, APC bajo
  (≈ USD 485 / 650 EUR), ideal para "data papers" ambientales.

**Si el enfoque es monitoreo de carbono/ecosistemas (páramos, humedales,
sabanas) con componente de teledetección/GIS:**
- [Remote Sensing (MDPI)](https://www.mdpi.com/journal/remotesensing) —
  **Q1 confirmado** (SJR y CiteScore percentil 93%), open access, APC ≈
  CHF 2.700 (~USD 3.000–3.400). Tiene special issues sobre monitoreo
  ambiental con GIS/teledetección.
- [Global Journal of Environmental Science and Management](https://www.gjesm.net/)
  — **Q1 solo en algunas categorías** (Architecture, Social Sciences,
  Agricultural and Biological Sciences); en la categoría específica
  **Environmental Science es Q2** (CiteScore 5.8 general). Útil si el
  artículo se enmarca en una de esas categorías Q1, no garantizado si se
  clasifica estrictamente como "Environmental Science". APC ≈ USD 1.200
  (fee publicado) a USD 2.991 (estimado SCImago).
- [Ecosistemas (AEET)](https://revistaecosistemas.net/) — **Q4 en JCR/WoS**
  (no Q1, confirmado), open access sin costo de publicación (financiada por
  AEET). Se mantiene solo como opción de respaldo regional en español, no
  como candidata Q1.

**Conclusión de la validación:** las dos opciones Q1 más sólidas y sin
ambigüedad de categoría son **Scientific Data** y **GigaScience** (enfoque
datos abiertos/plataforma) y **Remote Sensing (MDPI)** (enfoque
carbono/teledetección). GJESM queda como opción condicionada a la categoría
de clasificación del artículo. Pendiente cruzar con el enfoque final que
defina el equipo (ver pregunta abierta "¿Revista o evento objetivo?" arriba).

## Entregables

(Pendiente — outline o borrador del artículo.)

## Referencias

- [F26 — espacio para papers/estudios](../../docs/requisitos/funcionalidades/wiki-y-conocimiento/f26-espacio-papers-estudios.md)
- [F14 — validación por comité científico](../../docs/requisitos/funcionalidades/datos-y-carga/f14-validacion-comite-cientifico.md)
- [docs/institucional/index.md](../../docs/institucional/index.md)

## Historial

| Fecha | Descripción |
|---|---|
| 2026-12-20 | Se crea la tarea a partir de lo hablado en la reunión del viernes 2026-12-18. Falta precisar objetivo específico, alcance, revista/evento y responsable. |
| 2026-12-29 | Investigación preliminar de revistas Q1 candidatas, separadas por enfoque "plataforma de datos abiertos" vs "monitoreo de carbono/ecosistemas". |
| 2026-12-29 | Validada la lista contra SCImago/Scopus: Scientific Data y GigaScience confirmadas Q1; Remote Sensing (MDPI) confirmada Q1; Biodiversity Data Journal bajó a Q2 (se descarta de la lista Q1); GJESM es Q1 solo en categorías no-ambientales (Q2 en Environmental Science); Ecosistemas (AEET) es Q4, queda solo como respaldo regional. Falta definir enfoque final del artículo con el equipo. |
