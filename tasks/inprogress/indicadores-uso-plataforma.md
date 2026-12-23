# Indicadores de uso de la plataforma

**Estado:** en curso
**Creada:** 2026-12-20
**A cargo:** Vivi
**Sesión de Claude Code:** <pendiente de link>

## Objetivo

Diseñar e implementar un sistema de seguimiento del uso de la plataforma Colflux: quién entra, con qué frecuencia, qué funcionalidades usa, y qué métricas de uso tenemos disponibles hoy. El objetivo es tener visibilidad continua (no solo un reporte puntual) para poder reportar al equipo/stakeholders y priorizar mejoras según uso real.

## Contexto

Punto de partida: hoy no está claro si existe algún tracking de uso (logs de acceso, analytics, dashboards). Hay que primero relevar qué hay actualmente en `backend/` y `frontend/` antes de diseñar nada nuevo (logs de autenticación, logs de acceso, algún analytics ya integrado, etc.).

Preguntas a responder en el diseño:
- ¿Quiénes son los usuarios y con qué rol entran? (ver si hay distinción por tipo de usuario/entidad, relacionado con `super-admin-admin-entidad.md`)
- ¿Qué frecuencia de uso tienen? ¿Picos por fecha/evento?
- ¿Qué secciones/funcionalidades se usan más (mapa, dashboards, carga de datos, chatbot)?
- ¿Con qué herramienta lo vamos a medir? (logs propios en backend, Google Analytics/Plausible/Matomo en frontend, o ambos)
- ¿Dónde se va a visualizar esto? (dashboard interno, reporte periódico, panel de super-admin)

## Plan

- [ ] Relevar qué logging/tracking existe hoy en `backend/` (auth, accesos, endpoints) y en `frontend/` (analytics, eventos de UI)
- [ ] Definir qué indicadores clave queremos (usuarios activos, frecuencia de login, funcionalidades más usadas, uso por entidad/rol)
- [ ] Decidir herramienta(s) de tracking (logs propios vs. servicio externo de analytics)
- [ ] Diseñar dónde se van a visualizar los indicadores (dashboard interno / panel admin)
- [ ] Documentar la decisión en `docs/arquitectura/` si implica una decisión técnica nueva
- [ ] Implementar la captura de datos
- [ ] Implementar la visualización/reporte

## Entregables

(Pendiente)

## Referencias

- `tasks/done/super-admin-admin-entidad.md` — roles y entidades, relevante para segmentar el uso por tipo de usuario.

## Historial

| Fecha | Descripción |
|---|---|
| 2026-12-20 | Se crea la tarea. Falta relevar qué tracking existe hoy antes de diseñar la solución. |
