# Revisar metadata para torres eddy (torre EC)

**Estado:** hecho
**Creada:** 2026-12-20
**A cargo:** Vivi
**Sesión de Claude Code:** sesión actual (ver transcript local)

## Objetivo

Revisar y rehacer el diseño de metadato/dato para torre EC (eddy covariance,
metodología de torres Eddypro/ReddyProc), mismo ejercicio ya hecho para
Flujos CO2 (cámaras GEI), Biomasa, COS y MOM: separar lo que es **metadato**
(torre, instrumentos, ubicación, protocolo de correcciones, nivel de
confianza) de lo que es **dato** (serie de flujos/variables medidas), y
dejarlo alineado con el modelo de datos real que se está usando hoy para
torres.

## Contexto

El primer diseño de esta plantilla (`docs/arquitectura/plantilla-metadato-dato-co2.md`,
2026-11-01) quedó **obsoleto por partida doble**:

1. Al validarlo contra el equipo de datos, se confirmó que el pedido real
   detrás de "Flujos CO2/CH4" era la metodología de **cámaras GEI
   manuales** (`MuestraGEI`/`SubmuestraGEI`), no torre EC — por eso se
   implementó `plantilla-metadato-dato-co2-camaras.md` en su lugar, y torre
   EC quedó sin su propia plantilla.
2. Mientras tanto, en [[cargar-datos-torre-guatavita-eddypro]] se decidió
   que la base de datos solo guarda el **promedio diario** por torre (no el
   detalle semihorario), y se diseñaron las entidades nuevas
   `MuestraTorreDiaria`/`SubmuestraEddyDiaria`/`SubmuestraReddyDiaria`
   (ver "Revisión 2026-11-01" en `docs/arquitectura/modelo-datos-torre-ec.md`)
   — esto invalida la estructura de "dato" del documento original, que
   modelaba una fila por torre+fecha+hora.

Esta tarea cuelga del plan marco [[subida-descarga-formato-metadato-dato-por-metodologia]],
que ya lista a torre EC como metodología pendiente (junto con CH4).

**Hallazgo (2026-12-20), al revisar el estado real del backend:** el
documento `modelo-datos-torre-ec.md` también está desactualizado respecto al
código — lo implementado no son las entidades `MuestraTorreDiaria`/
`SubmuestraEddyDiaria`/`SubmuestraReddyDiaria` de la "Revisión 2026-11-01",
sino `MuestraTorre`/`SubMuestraTorre` (`backend/app/models/torre.py`): una
`MuestraTorre` por torre+variable (`tipo_variable`, ej. `co2_flux`, `ustar`,
`nee_f`) y una `SubMuestraTorre` por día (`fecha`, `valor`,
`pct_calidad_buena`, `n_registros_validos`) — formato largo, no ancho.
Además, **la carga del dato (.txt/.csv de Eddypro) ya está implementada**:
`importar_torre` (`backend/app/api/etl/views.py:738`) agrega el archivo
semihorario a promedio diario y lo aplana con
`app/api/etl/preprocesamiento_torre.py`.

El metadato de la torre (ubicación, alturas, equipo, instrumentos) también
ya tiene modelo: `TorreEc` (`sitio`, `fecha_instalacion`, `utc`,
`altura_canopy`/`altura_torre`/`altura_anemometro`,
`frecuencia_adquisicion`, `equipo_principal`, `configuracion_principal`) +
`ConfiguracionSensorGas` (tubería por gas) + `TorreFuenteEnergia`. **El gap
real no es de modelo, es de autoservicio**: `importar_torre` exige un
`torre_id` que ya exista, y hoy una `TorreEc` solo se puede crear desde
`/admin` de Django — no hay plantilla de metadato ni formulario en
`/reportar` para que alguien cree/edite una torre (con su ubicación y
atributos) sin acceso de admin, a diferencia de Flujos/Biomasa/COS/MOM que
ya tienen ese flujo de autoservicio completo. El código lo marca explícito:
`# Faltan CH4, MOM, COS y torre EC` sobre `_HOJAS_PLANTILLA`
(`backend/app/api/etl/views.py:4854`).

## Plan

- [x] Relevar qué atributos trae el archivo de metadato/configuración real
      de la torre — apareció en `files/objetivo2/bibliografia/TorresEC/
      Formato_campo_metadatos_Torres.docx` (guía de diligenciamiento del
      equipo de campo, con vocabulario estandarizado) — y cruzarlos contra
      `TorreEc`/`ConfiguracionSensorGas`/`TorreFuenteEnergia`/`Sitio`/
      `Equipo`/`DisturbioManual`. Documentado en
      [plantilla-metadato-dato-torre-ec.md](../../docs/arquitectura/plantilla-metadato-dato-torre-ec.md):
      de ~40 atributos, 20 ya tienen campo, 5 no existen en ningún lado
      (`codigo_proyecto`, `sitio_urbano_cercano`, `clima_koeppen`, y 2 sin
      ancla), 8 pares modelo/serial de equipo necesitan rediseño (un solo
      slot `equipo_principal` hoy, se necesitan 8 roles), y 5 de
      cobertura/disturbio/estado existen como catálogo pero no tienen
      dónde colgar porque **torre EC no tiene `UnidadMuestreo`** (a
      diferencia de las demás metodologías, cuelga directo de `Sitio`).
- [x] Diseñar la plantilla de **metadato de torre** (crear/editar `TorreEc`
      vía formulario o Excel con diccionario de datos, igual que las otras
      metodologías) para que alguien sin acceso a `/admin` pueda registrar
      una torre nueva con su ubicación y atributos — hoy es el único paso
      manual que bloquea usar `importar_torre` de punta a punta. Implementado
      (2026-12-29) como hoja "Torre EC Metadato" en la plantilla descargable
      de `/participacion` (card Flujos), resolviendo las 4 notas abiertas
      (`TorreEquipo` con 8 roles, `TorreEc.unidad_muestreo` 1:1, catálogo de
      Fuente reemplazado, campos sueltos `Proyecto.codigo`/
      `Sitio.sitio_urbano_cercano`/`clima_koeppen`) — ver
      [plantilla-metadato-dato-torre-ec.md](../../docs/arquitectura/plantilla-metadato-dato-torre-ec.md).
      El formulario de autoservicio en `/reportar` para crear la `TorreEc`
      sin pasar por `/admin` queda pendiente (solo se resolvió la plantilla).
- [ ] Relevar qué columnas del archivo real de Eddypro/ReddyProc
      (`files/archivos-torres/eddypro_Guatavita_2_2024_full_output_2025-04-27T022924_adv.csv`
      y `Guatavita_2_ReddyProc_2023_2024_output (1)(in).csv`) corresponden a
      metadato vs. dato, y confirmar que ya están cubiertas por
      `MuestraTorre.tipo_variable`/`importar_torre`.
- [ ] Rehacer `docs/arquitectura/plantilla-metadato-dato-co2.md` y
      `docs/arquitectura/modelo-datos-torre-ec.md` (desactualizados respecto
      al código real) con el diseño actualizado, o fusionarlos en un
      documento nuevo específico de torre EC.
- [x] Evaluar si corresponde ya habilitar en `Participacion.tsx` la carga
      de metadato de torre (hoy la card "Torre EC" (`key: 'torre'`) solo
      permite subir el dato semihorario, no crear la torre en sí). Resuelto:
      se quitó la condición que ocultaba "Descargar plantilla"/"Ver detalle"
      cuando la fuente activa era "torre" — la descarga de la card "Flujos"
      ya trae la hoja "Torre EC Metadato" sin importar la fuente seleccionada.

## Entregables

- [Diccionario de datos — Torre EC (metadato)](../../docs/arquitectura/plantilla-metadato-dato-torre-ec.md)
  — relevamiento completo contra el modelo, con 4 notas de diseño abiertas
  (ancla sin `UnidadMuestreo`, roles de equipo, catálogo de fuente de
  energía, redundancia tubo CO₂) pendientes de validar antes de
  implementar.

## Referencias

- [[subida-descarga-formato-metadato-dato-por-metodologia]] — plan marco.
- [[cargar-datos-torre-guatavita-eddypro]] — define el modelo diario y el
  estado de implementación del backend para torre EC.
- `docs/arquitectura/plantilla-metadato-dato-co2.md` — diseño original,
  obsoleto (metodología equivocada + granularidad vieja).
- `docs/arquitectura/modelo-datos-torre-ec.md` — modelo de datos vigente
  (sección "Revisión 2026-11-01").
- `docs/conocimiento/datos-torres-eddypro-reddyproc.md` — qué significan
  las columnas de los archivos Eddypro/ReddyProc.
- `docs/arquitectura/plantilla-metadato-dato-co2-camaras.md` — mismo
  ejercicio para cámaras GEI, modelo a seguir en estructura.

## Historial

| Fecha | Descripción |
|---|---|
| 2026-12-20 | Se crea la tarea: pendiente de retomar la plantilla metadato/dato de torre EC, obsoleta desde que (1) se confirmó que "Flujos CO2" era cámaras GEI y no torre EC, y (2) se decidió guardar solo el promedio diario por torre. |
| 2026-12-20 | La usuaria comenta que el metadato de la torre viene en un `.txt` aparte con atributos propios de la torre, y pregunta si se puede tener una plantilla de metadato para que alguien pueda cargar ubicación/atributos de una torre. Al revisar el backend se confirma que el modelo de metadato (`TorreEc`/`ConfiguracionSensorGas`/`TorreFuenteEnergia`) y la carga del dato (`importar_torre`) **ya existen** — el gap real es que una `TorreEc` solo se puede crear desde `/admin`, no hay plantilla/formulario de autoservicio en `/reportar` para registrar una torre nueva. Se detecta además que `modelo-datos-torre-ec.md` está desactualizado: lo implementado es `MuestraTorre`/`SubMuestraTorre` (formato largo por variable), no las entidades `*Diaria` que describe el documento. Se reescribe el Plan de esta tarea para priorizar la plantilla de metadato de torre sobre el rediseño del dato (que ya funciona).|
| 2026-12-21 | La usuaria ubica el archivo real de metadato: no es un `.txt` suelto sino `files/objetivo2/bibliografia/TorresEC/Formato_campo_metadatos_Torres.docx` (guía de diligenciamiento del equipo de campo, con vocabulario estandarizado por campo) + `Anexo 03. Formatos de adquisición de datos en campo.docx` en el mismo directorio (sin revisar todavía). Se hace el relevamiento completo cruzando contra el modelo y se documenta en [[plantilla-metadato-dato-torre-ec]] (nuevo). Quedan 4 decisiones de diseño sin resolver antes de implementar: (1) torre EC no tiene `UnidadMuestreo`, así que cobertura/disturbio/estado_actual/codigo_metadato/parcela no tienen dónde colgar — se recomienda darle una `UnidadMuestreo` 1:1 a `TorreEc` en vez de duplicar el patrón; (2) se necesitan 8 roles de equipo (anemómetro, analizador CO₂/CH₄, adquisición, retención, procesamiento, biomet, estación complementaria), hoy solo hay un slot `equipo_principal`; (3) el catálogo `TorreFuenteEnergia.FUENTE_CHOICES` no coincide con el de la guía de campo; (4) `TorreEc.longitud_tubo_sensor_co2`/`diametro_tubo_sensor_co2` son redundantes con `ConfiguracionSensorGas` (gas=CO2). |
| 2026-12-29 | Se implementan las 4 notas abiertas y la plantilla de metadato: modelo `TorreEquipo` (8 roles), `TorreEc.unidad_muestreo` (OneToOne), `Proyecto.codigo`, `Sitio.sitio_urbano_cercano`, `TorreFuenteEnergia.FUENTE_CHOICES` reemplazado por el vocabulario del PDF, y `clima_koeppen` resuelto reutilizando `ClasificacionTipo`/`ValorClasificacionTipo` (categoría "Clima"). Migración generada y aplicada en desarrollo. En `backend/app/api/etl/views.py` se agrega la vista `torre_ec_metadato` y la hoja "Torre EC Metadato" a `_HOJAS_PLANTILLA` (metodología "flujos"). En frontend se quita la condición que ocultaba la plantilla para la fuente "torre". Verificado end-to-end: `plantilla_vacia`/`plantilla_detalle` devuelven las 3 hojas con catálogos resueltos correctamente. Queda pendiente el formulario de autoservicio en `/reportar` para crear la torre sin pasar por `/admin`, y completar el catálogo Köppen con el equipo de campo (solo se cargaron valores de ejemplo). Tarea movida a `done/`. |
