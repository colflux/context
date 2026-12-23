# Corregir 500 en /api/geo/sitios/ que dejaba el mapa sin datos

**Estado:** hecho — mergeado, desplegado y confirmado en producción
**Creada:** 2026-11-29
**A cargo:** Viviana
**Sesión de Claude Code:** https://claude.ai/code/session_019pTWH1SkXsx4HiQLkuwYy6

## Objetivo

Que `/mapas` en producción (`colflux.com`) vuelva a mostrar los sitios
georreferenciados: el visor estaba completamente vacío.

## Contexto

Viviana reportó que el visor de `/mapas` no mostraba nada. Diagnóstico:
`GET /api/geo/sitios/` devolvía 500 en producción (confirmado con `curl`
contra `44.213.47.34:80` — el 443/HTTPS además está rechazando conexiones,
de ahí el "No seguro" del navegador, pero eso es un problema aparte de
nginx/certificado, no tocado acá).

Causa raíz: el refactor a catálogos genéricos de cobertura/ecosistema/
disturbio (commit `b794cbc` del backend) movió `DisturbioManual` y
`EcosistemaManual` de `Sitio` a `UnidadMuestreo`, pero `sitios_geojson`
(`backend/app/api/geo/views.py`) seguía usando `Sitio.disturbio` /
`sitio.disturbio.estado_conservacion` — campos que ya no existen →
`FieldError` → 500 sin traza visible (DEBUG=False en producción).

## Plan

- [x] Diagnosticar el 500 (reproducido localmente contra el backend en
      docker, traza completa vía `manage.py shell`)
- [x] Corregir `sitios_geojson`: quitar `disturbio` del `select_related` y
      recalcular `estado_conservacion` desde
      `unidades_muestreo.ecosistemas_manuales` (mismo camino que
      `resumen_categorico`)
- [x] Verificar localmente: 500 → 200 con 480 features tras el fix
- [x] Commit + PR: [`backend#37`](https://github.com/colflux/backend/pull/37)
- [x] Mergear el PR
- [x] Desplegar a producción
- [x] Confirmar visualmente en `colflux.com/mapas` que el mapa vuelve a
      pintar sitios
- [ ] (Aparte, no bloqueante) Revisar por qué 443/HTTPS rechaza conexiones
      en el servidor de producción

## Entregables

- PR [`colflux/backend#37`](https://github.com/colflux/backend/pull/37)

## Referencias

- `docs/arquitectura/` — no se tocó decisión de arquitectura, es un bug de
  código desalineado tras un refactor ya documentado
- Commit que introdujo el refactor: `b794cbc` ("Rediseñar cobertura/
  ecosistema/disturbio sobre un catálogo de clasificación genérico")

## Historial

| Fecha | Descripción |
|---|---|
| 2026-11-29 | Viviana reporta que `/mapas` no muestra datos. Se diagnostica 500 en `/api/geo/sitios/` por campos `Sitio.disturbio`/`estado_conservacion` eliminados en un refactor previo. Se corrige, se verifica localmente y se abre `backend#37`. Queda pendiente mergear y desplegar. |
| 2026-11-30 | PR #37 mergeado y desplegado a producción; confirmado que `colflux.com/mapas` vuelve a mostrar los sitios. Queda abierto, aparte, el problema no bloqueante de 443/HTTPS rechazando conexiones en el servidor. |
