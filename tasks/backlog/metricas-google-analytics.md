# Métricas de Google Analytics

**Estado:** pendiente
**Creada:** 2026-12-30
**A cargo:** Viviana
**Sesión de Claude Code:** <https://claude.ai/code/session_xxxxx>

## Objetivo

Tener métricas de uso de la plataforma vía Google Analytics (GA4): instalarlo
en el `frontend/` y dejar un primer set de métricas disponibles (visitas,
usuarios, secciones más visitadas).

## Contexto

Relacionado con [[indicadores-uso-plataforma]] (en curso), que plantea el
diseño más amplio de indicadores de uso y ya menciona Google Analytics como
una de las herramientas posibles. Esta tarea es la implementación concreta
de esa opción.

## Plan

- [ ] Crear/confirmar la propiedad GA4 para Colflux y obtener el ID de medición.
- [ ] Integrar el script de GA4 en `frontend/` (revisar si conviene vía
      `index.html` o un hook/provider de React, y cómo afecta el consentimiento
      de cookies si aplica).
- [ ] Definir qué eventos/páginas clave trackear (mapa, dashboards, carga de
      datos, chatbot) para que se alinee con lo que busca `indicadores-uso-plataforma`.
- [ ] Verificar que los datos lleguen al panel de GA4 en producción.

## Entregables

(Pendiente)

## Referencias

- `tasks/inprogress/indicadores-uso-plataforma.md`

## Historial

| Fecha | Descripción |
|---|---|
| 2026-12-30 | Se crea la tarea. |
