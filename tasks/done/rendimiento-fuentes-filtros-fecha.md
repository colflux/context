# Rendimiento: filtros de fecha, panel "Espacial", Fuentes de datos y Vista tipo Excel

**Estado:** hecha
**Creada:** 2026-11-30
**Cerrada:** 2026-12-07
**A cargo:** Viviana
**Sesión de Claude Code:** <pendiente de link>

## Objetivo

Resolver varios focos de lentitud reportados por el usuario: carga del mapa al
filtrar por día, carga de "Fuentes de datos" en Gestión de datos, y (pendiente)
carga de la "Vista tipo Excel" al entrar al detalle de una fuente.

## Contexto

Diagnóstico de tres causas independientes y compuestas:

1. **Falta de `CONN_MAX_AGE`** en `backend/colflux/settings.py`: la base es
   Postgres remota en RDS (`*.c0d0gwwcsw3b.us-east-1.rds.amazonaws.com`), y sin
   reutilizar conexión cada request pagaba ~1.5-2s de handshake TLS, sin
   importar qué tan rápida fuera la query en sí (~0.1s). Fix: `CONN_MAX_AGE=60`
   + `CONN_HEALTH_CHECKS=True`. Esto es la causa dominante de lentitud general
   en toda la app (cada worker de gunicorn paga el costo solo en su primera
   request tras un restart; no es un bug recurrente, es warm-up esperado).

2. **Faltaban índices en `fecha`** en `SubmuestraGEI`, `MuestraBiomasa`,
   `SubmuestraSuelo`, `SubMuestraTorre` — filtrar por un solo día forzaba
   sequential scan. Fix: `db_index=True` + migración `0134_...`.

3. **N+1 en "Fuentes de datos"**: `FuenteDatosSerializer` resolvía
   `ultima_carga_importada_id` y `carga_bronce_pendiente_id` con una query por
   fuente (34 queries / 5.9s con 14 fuentes), más faltaba `institucion` en el
   `select_related`. Fix: `backend/app/api/datos/views.py` precalcula ambos
   mapas en bloque (2 queries agregadas con `distinct()`) y los pasa por
   `context` al serializer (`backend/app/api/datos/serializers.py`), que cae al
   query de a uno solo si no viene el context (sigue sirviendo al CRUD de un
   solo objeto sin romper nada). Verificado: 34→5 queries, 5.9s→0.5-0.6s.

4. **Fetch eager del panel "Espacial"**: en `FilterPanel.tsx` las 4 queries de
   Región/Departamento/Municipio/Vereda se disparaban siempre, aunque el
   acordeón estuviera cerrado. Fix: `Collapsible.tsx` ahora soporta modo
   controlado (`open`/`onToggle`), y esas 4 queries quedan `enabled` solo
   cuando el usuario abre "Espacial".

5. **"Vista tipo Excel" (2026-12-06)**: la vista `EtlUploadBronce.tsx` llama a
   `GET /fuentes-datos/{fuente}/carga/{carga}/bronce/` (`listar_bronce`,
   `backend/app/api/etl/views.py`), que sí pagina las filas correctamente
   (50/página, `prefetch_related`) — el problema no era ahí. El cuello de
   botella era `errores_por_columna`: en cada request (cada página, cada
   filtro de columna) se recalculaba agregando `CeldaBronce` de **toda la
   hoja** (`error__isnull=False`, sin paginar, join sin índice en `error`) —
   con una hoja de miles de filas × decenas de columnas, eso es decenas de
   miles de celdas escaneadas contra la base remota en cada carga de página.
   Fix: los errores de celda solo cambian cuando se corre la validación
   (`_escribir_errores_en_celdas`), así que ahí mismo se cuenta una vez y se
   cachea en `CargaArchivo.hojas[hoja]["errores_por_columna"]`; `listar_bronce`
   ahora lee ese cache (con fallback a la query vieja para cargas procesadas
   antes de este cambio, que no tienen el cache poblado todavía).
   Verificado con `CaptureQueriesContext` sobre una carga real (COS, 717
   filas): la query de agregación pesada desaparece del request de
   `listar_bronce` una vez poblado el cache.

**Idea de seguimiento, sin decidir ni empezar:** separar la lógica de
validación de columnas (`_validar_columna`, con sus tipos de error
`nulo_obligatorio`/`tipo_invalido`/`longitud_excedida`/`fuera_de_vocabulario`)
en un módulo propio, para eventualmente poder mapear cada tipo de error a una
sugerencia de corrección concreta en la vista tipo Excel (ej. "fuera_de_vocabulario"
→ sugerir el valor del catálogo más parecido). Registrada como tarea aparte:
`tasks/backlog/modulo-validaciones-sugerencias-correccion.md`.

## Plan

- [x] Diagnosticar y arreglar lentitud de mapa/filtros con filtro por día
- [x] Diagnosticar y arreglar lentitud de "Fuentes de datos"
- [x] Diagnosticar y arreglar lentitud de "Vista tipo Excel" (detalle de fuente)

## Entregables

(Pendiente — PR aún no abierto, cambios hechos directo en los repos de código
durante la sesión.)

## Referencias

- `backend/colflux/settings.py` — `CONN_MAX_AGE`/`CONN_HEALTH_CHECKS`
- `backend/app/models/{co2,biomasa,suelo,torre}.py` — índices en `fecha`
- `backend/app/api/datos/views.py`, `serializers.py` — fix N+1 fuentes
- `frontend/src/components/common/Collapsible.tsx`,
  `frontend/src/features/filters/FilterPanel.tsx` — fetch lazy de "Espacial"
- `backend/app/api/etl/views.py` (`listar_bronce`, `_escribir_errores_en_celdas`) —
  cache de `errores_por_columna` en `CargaArchivo.hojas`

## Historial

| Fecha | Descripción |
|---|---|
| 2026-11-30 | Se crea la tarea retroactivamente, resumiendo el diagnóstico y fix de 3 focos de lentitud ya resueltos en la sesión (conexión DB remota sin reuso, índices faltantes en `fecha`, N+1 en Fuentes de datos) y el fetch eager del panel Espacial. |
| 2026-12-06 | Se reporta lentitud nueva en "Vista tipo Excel" (detalle de fuente, pestañas COS Dato/Metadato) — queda pendiente de diagnóstico. |
| 2026-12-07 | Se diagnostica la causa en "Vista tipo Excel": `errores_por_columna` se recalculaba agregando toda la hoja (sin paginar) en cada request de `listar_bronce`. Se cachea el conteo en `CargaArchivo.hojas[hoja]` al momento de validar (`_escribir_errores_en_celdas`), con fallback a la query vieja para cargas ya procesadas. Verificado con `CaptureQueriesContext` sobre una carga real (COS, 717 filas) y revertido el dato sintético de prueba usado para verificar. Se cierra la tarea: los 4 focos de lentitud reportados quedan resueltos. Queda registrada aparte (sin empezar) la idea de un módulo de validaciones para sugerencias de corrección, en `tasks/backlog/modulo-validaciones-sugerencias-correccion.md`. |
