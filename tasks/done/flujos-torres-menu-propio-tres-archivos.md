# Menú propio "Flujos - Torres" con carga de 3 archivos (EddyPro, ReddyProc, metadato)

**Estado:** hecho
**Creada:** 2026-12-29
**A cargo:** Viviana
**Sesión de Claude Code:** (sin link disponible — retomar desde `context`)

## Objetivo

Hoy, al reportar datos de Torre EC (eddy covariance) desde `/participacion`, la
fuente "Torre EC" reusa el mismo `FuenteDrawer` genérico de "Flujos (CO2/CH4)"
(selector Metodología → Entidad → Proyecto → 1 enlace/archivo → Descripción), que
solo permite adjuntar **un** archivo y termina llamando a `importar_torre`
(`backend/app/api/etl/views.py:795-894`), que únicamente sabe leer el crudo de
EddyPro.

La idea: que Torre EC tenga su propia entrada de menú ("Flujos - Torres",
diferenciada de "Flujos (CO2/CH4)" que hoy representa cámaras GEI) y que ese flujo
permita subir **3 archivos a la vez** en una sola carga:

1. Archivo crudo de EddyPro (full output / adv) — ya soportado hoy.
2. Archivo de salida de ReddyProc (gap-filling/partitioning: NEE, Reco, GPP) — **no
   soportado todavía**, aunque `MuestraTorre.TIPO_VARIABLE_CHOICES`
   (`backend/app/models/torre.py`) ya contempla `nee_f`/`reco`/`gpp_f`/`ustar_used`
   como opciones de variable, pendientes de que algo las llene.
3. Archivo de metadato de la torre — en la práctica **no es un .txt plano genérico**,
   es el archivo `.metadata` que exporta el propio datalogger (formato INI,
   sección `[Site]`/`[Station]`/`[Timing]`/`[Instruments]`), ver "Referencias".

**Validado contra un ejemplo real** (`2026-06-01T020000_AIU-2331/`, ver
Referencias): el esquema de 3 archivos es correcto y suficiente. Mapeo contra lo
que trae esa carpeta:

- EddyPro → `eddypro/eddypro_exp_full_output_...csv` (o `fluxnet_...csv`).
- ReddyProc → no sale del datalogger, es un procesamiento posterior aparte (paquete
  R ReddyProc); el ejemplo disponible es el archivo suelto
  `Guatavita_2_ReddyProc_2023_2024_output (1)(in).csv`.
- Metadato → el archivo `*.metadata` (INI) de esa carpeta.

El resto de archivos de esa carpeta **no hace falta pedirlos como carga aparte**:
`*.data`/`*-biomet.data`/`*-biomet.metadata` son insumos internos que EddyPro ya
consume para producir el `full_output` (no se suben a la plataforma);
`*-li7700.status` es un log de diagnóstico del analizador de gas; `system_config/`
es configuración interna del equipo; `eddypro.log`/`*.eddypro` son bitácora/config
de la corrida de EddyPro, útiles como trazabilidad pero no como dato a parsear.

## Contexto

Explorado en esta sesión (sin tocar código, solo lectura):

- `FuenteDatos` (`backend/app/models/datos.py:67-109`) tiene **un solo** campo
  `url`/archivo por fuente — no modela "1 fuente trae N archivos". Habría que
  decidir si se agregan N campos de archivo específicos para torre, un modelo de
  adjuntos 1:N, o se mantiene 1 `FuenteDatos` por archivo pero agrupados por un
  identificador común de "carga".
- `FuenteDrawer.tsx` (`frontend/src/components/admin/fuentes/FuenteDrawer.tsx:48-192`)
  ya tiene una rama especial `esTorre = metodologia === 'flujos' && fuenteTipoContext
  === 'torre'` que oculta el campo de archivo y redirige a `/etl/upload-torre` — es
  el punto de partida lógico para un formulario propio de 3 archivos, pero hoy no
  tiene UI para adjuntarlos ahí.
- No existe ninguna implementación de ReddyProc en el código (ni parser, ni mapeo de
  columnas) — solo se menciona en docs de `context` como "pendiente".
- El formato real del archivo de metadato del datalogger se encontró en
  `context/files/archivos-torres/2026-06-01T020000_AIU-2331/` (ver Referencias):
  es un volcado completo de una estación (no solo "el metadato"), con:
  - `*.data` / `*.metadata` (torre principal, formato INI `;GHG_METADATA`)
  - `*-biomet.data` / `*-biomet.metadata` (sensores biomet, formato INI
    `;GHG_BIOMET_METADATA`)
  - `*-li7700.status` (status del analizador de gas)
  - `eddypro/` (salidas ya procesadas por EddyPro: `full_output`, `fluxnet`, `biomet`,
    `.log`, `.eddypro` de configuración)
  - `system_config/` (configuración de la estación/datalogger, no es dato de campo)

  El archivo `.metadata` (INI) ya trae varios de los atributos que recién se agregaron
  a la plantilla "Torre EC Metadato" de esta sesión (ver
  `docs/arquitectura/plantilla-metadato-dato-torre-ec.md`): `site_name`, `altitude`,
  `latitude`/`longitude`, `canopy_height`, modelo/serial de instrumentos
  (`instr_N_manufacturer`/`instr_N_model`/`instr_N_sn`), `north_offset`, separaciones
  norte/sur/este/oeste/vertical, `tube_length`. Esto abre una oportunidad futura:
  **autocompletar la plantilla de metadato a partir de este archivo**, en vez de
  pedirle a la persona que lo tipee a mano en Excel — pero es una decisión de diseño
  aparte, no asumir que se hace junto con esta tarea.

## Plan

- [x] Definir si "Flujos - Torres" es una entrada de menú nueva o se queda como
      hoy — se decidió **mantenerlo dentro de la card "Flujos" existente**
      (sin card/menú propio); lo que cambió es que `/etl/upload-torre` pasó de 1
      formulario a 3 secciones (EddyPro / ReddyProc / Metadato).
- [x] Definir el modelo de datos para "N archivos por carga de torre" — se
      decidió **no crear modelos nuevos**: los 3 archivos se suben por separado
      en momentos distintos (no un solo POST con 3 archivos), cada uno genera su
      propio `CargaArchivo` igual que ya hacía EddyPro.
- [x] Definir el formato esperado del archivo de ReddyProc y mapeo a
      `MuestraTorre.tipo_variable` — mapeado contra el ejemplo real
      (`Guatavita_2_ReddyProc_2023_2024_output (1)(in).csv`): se usa el escenario
      de umbral de u* `uStar` (`NEE_uStar_f`→`nee_f`, `Reco_uStar`→`reco`,
      `GPP_uStar_f`→`gpp_f`, `Ustar_uStar_Thres`→`ustar_used`), descartando los
      escenarios de incertidumbre U05/U50/U95.
- [x] Definir el alcance del parseo del `.metadata` — se decidió
      **previsualizar y pedir confirmación** antes de escribir en
      `TorreEc`/`TorreEquipo`/`ConfiguracionSensorGas` (nunca sobrescribir en
      silencio lo cargado a mano por la plantilla Excel).
- [x] Backend: 3 endpoints nuevos bajo `/api/fuentes-datos/<id>/` —
      `importar-torre-reddyproc/`, `previsualizar-torre-metadata/`,
      `aplicar-torre-metadata/` (`backend/app/api/etl/views.py`,
      `preprocesamiento_torre.py`, `urls.py`).
- [x] Frontend: `EtlUploadTorre.tsx` con 3 secciones (EddyPro/ReddyProc/Metadato),
      la de metadato con tabla de revisión y checkboxes antes de aplicar.

## Entregables

Implementado en `backend/` (`app/api/etl/preprocesamiento_torre.py`,
`app/api/etl/views.py`, `app/api/urls.py`) y `frontend/`
(`src/pages/EtlUploadTorre.tsx`, `src/services/etl.service.ts`,
`src/hooks/useImportarTorreReddyProc.ts`, `src/hooks/useMetadataTorre.ts`,
`src/types/index.ts`). Verificado end-to-end con los archivos reales de
`files/archivos-torres/` vía curl contra los 3 endpoints nuevos (ReddyProc:
4 variables × 732 días importados; metadato: 3 instrumentos detectados y
aplicados correctamente a `TorreEc`/`TorreEquipo`/`ConfiguracionSensorGas`) y
`npx tsc --noEmit` sin errores. No se pudo probar la subida de archivo real
dentro del navegador automatizado (limitación de la herramienta), pero la UI
se confirmó renderizando las 3 pestañas correctamente.

## Referencias

- Ejemplos reales de archivos de torre en
  `context/files/archivos-torres/`:
  - `2026-06-01T020000_AIU-2331/` — volcado completo de estación (datalogger),
    incluye `.metadata` (formato real del "metadato .txt" mencionado por la
    usuaria) y carpeta `eddypro/` con salidas ya procesadas.
  - `eddypro_Guatavita_2_2024_full_output_2025-04-27T022924_adv.csv` — ejemplo de
    crudo EddyPro ya soportado por `importar_torre`.
  - `Guatavita_2_ReddyProc_2023_2024_output (1)(in).csv` — ejemplo de salida
    ReddyProc, formato aún no relevado/mapeado.
- `docs/arquitectura/plantilla-metadato-dato-torre-ec.md` — plantilla de metadato de
  torre implementada en esta misma sesión (2026-12-29).
- `docs/conocimiento/datos-torres-eddypro-reddyproc.md` (si existe) — notas previas
  sobre la distinción EddyPro/ReddyProc.

## Historial

| Fecha | Descripción |
|---|---|
| 2026-12-29 | Se crea la tarea a partir de un pedido de la usuaria durante la sesión de implementación de la plantilla de metadato de Torre EC. Se decide solo documentar por ahora (no implementar) — alcance, modelo de datos y formatos de ReddyProc/metadato quedan por definir en una sesión futura. Se encontró el ejemplo real del archivo de metadato del datalogger en `files/archivos-torres/2026-06-01T020000_AIU-2331/`. |
| 2026-12-29 | Implementado en la misma sesión: la usuaria pidió avanzar con el alcance completo (UI + parseo). Se agregó soporte de ReddyProc (escenario `uStar`) y de `.metadata` (previsualización + aplicación confirmada) a `/etl/upload-torre`, sin crear modelos nuevos ni cambiar la ubicación del menú. Verificado con los archivos reales del repo. Pendiente para una sesión futura: completar el catálogo Köppen, el formulario de autoservicio en `/reportar` para crear `TorreEc`/`UnidadMuestreo` sin pasar por `/admin`, y revisar si conviene extender el parseo de `.metadata` a más campos (hoy solo cubre `[Site]`/`[Station]`/`[Timing]`/`[Instruments]`, ignora `[FileDescription]`). |
