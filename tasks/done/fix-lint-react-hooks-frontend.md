# Arreglar errores de eslint (react-hooks/set-state-in-effect y otros) en frontend

**Estado:** hecho
**Creada:** 2026-11-29
**A cargo:** Viviana
**Sesión de Claude Code:** https://claude.ai/code/session_019pTWH3SQ1S6Wh5q7qkb2Ur

## Objetivo

Una compañera avisó en una reunión que había que revisar "errores en el front" y compartió un HTML Formatter y Sublime Text como herramientas sugeridas. En vez de eso, se corrió `tsc`/`eslint` sobre `frontend/` para encontrar los errores reales de código y corregirlos.

## Contexto

`npx eslint . --ext .ts,.tsx` reportaba 11 errores y 1 warning. `tsc --noEmit` ya estaba limpio.

## Plan

- [x] Correr `tsc --noEmit` y `eslint` para diagnosticar.
- [x] Corregir los 9 casos de `react-hooks/set-state-in-effect` (llamar `setState` dentro de un `useEffect` en vez de ajustarlo en el render): `FuenteDrawer.tsx`, `ProyectoDrawer.tsx`, `UsuarioDrawer.tsx`, `SiteDetailPanel.tsx` (x2), `DatosTableFilterInput.tsx`, `EtlReglaDetalle.tsx`. Se reemplazó el patrón `useEffect(() => { setX(...) }, [deps])` por comparar el valor actual contra el último visto (guardado en un `useState` adicional) y actualizar el estado directamente en el cuerpo del render — mismo comportamiento, sin el render en cascada que marca la regla.
- [x] Corregir variable sin usar (`_caso`) en `EtlReglaDetalle.tsx` (se reemplazó la destructuración por un `delete` sobre una copia del objeto).
- [x] Corregir `react-refresh/only-export-components` en `DatosTabs.tsx` y `TorreVariableTabs.tsx`: se movieron las constantes (`TABS`/`TabDef`, `VARIABLES_TORRE`) a archivos nuevos (`src/components/etl-datos/tabsDef.ts`, `src/components/etl-datos/variablesTorre.ts`) para que esos componentes solo exporten el componente.
- [x] Corregir warning de dependencia faltante (`onSelectSitio`) en `GeoMap.tsx`, reusando el `onSelectSitioRef` que ya existía en el archivo para el mismo propósito.
- [x] Validar con `tsc --noEmit`, `eslint` y `vite build` (los tres limpios) y una revisión visual rápida en `/mapas` sin errores de consola.

## Entregables

PR en `colflux/frontend`: https://github.com/colflux/frontend/pull/58

## Referencias

(Ninguna adicional — hallazgo surgió de una revisión ad-hoc pedida en una reunión de equipo, no de una tarea de roadmap previa.)

## Historial

| Fecha | Descripción |
|---|---|
| 2026-11-29 | Se crea y cierra la tarea en la misma sesión: se corrigieron los 11 errores y 1 warning de eslint en `frontend/`, validados con `tsc`/`eslint`/`vite build` limpios. |
