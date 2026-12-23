# Super admin global + admin limitado a su entidad (institución)

**Estado:** completada
**Creada:** 2026-12-06
**A cargo:** Viviana
**Sesión de Claude Code:** (completar con el link de esta sesión)

## Objetivo

Separar el nivel `admin` actual en dos:

- **`super_admin`**: acceso total a toda la plataforma, todas las instituciones.
- **`admin`**: queda limitado a gestionar datos (y usuarios) de **su propia
  institución**. Si necesita gestionar datos de otra institución, debe pedir
  permiso al admin de esa institución, quien puede otorgárselo.
- **Panel de seguimiento**: tanto `super_admin` como `admin` ven un panel
  con, por cada usuario de su jurisdicción, qué `FuenteDatos` subió y en
  qué `estado` está cada una.

## Contexto

Modelo actual (`backend/app/models/datos.py`): nivel en cascada global,
`Usuario.NIVELES_ACCESO = ("ciudadano", "investigador", "reportador",
"admin")`, sin ningún scope por institución — un `admin` hoy tiene acceso a
todo, sin distinción de institución. `Usuario.institucion` existe como FK
informativa (de dónde es la persona), pero no se usa para limitar permisos.

Ya existe el patrón de `SolicitudNivel` (modelo con estado
pendiente/aprobada/rechazada, resuelto por un admin) para pedir subir de
nivel — ver [[solicitud-subir-nivel]]. Este caso es análogo pero para pedir
acceso a otra institución, no a otro nivel.

También aplica el gap ya documentado en [[seguridad-api-backend]]: hoy los
ViewSets son `AllowAny`/sin permission_classes reales por rol — este cambio
requiere que el filtrado por institución se aplique de verdad a nivel de
backend (queryset + permission_classes), no solo en la UI.

## Decisiones de diseño (2026-12-06)

- **`super_admin` es un nuevo nivel** en la cascada existente, por encima de
  `admin`: `("ciudadano", "investigador", "reportador", "admin",
  "super_admin")`. Reutiliza `tiene_nivel()` tal cual.
- **La entidad es `Institucion`** (modelo ya existente). Por defecto, el
  `admin` gestiona los datos y usuarios cuya `institucion` coincide con su
  propio `Usuario.institucion`. No se crea un modelo "Entidad" nuevo.
- **Corrección de alcance tras revisar el caso real (2026-12-06):** la
  "entidad propietaria del dato" (`FuenteDatos.institucion`) es independiente
  de la institución del usuario que lo gestiona — el equipo de Javeriana
  rutinariamente carga/cura datos cuya entidad dueña es otra institución.
  Por eso el permiso cruzado **no es por institución completa, sino por
  `FuenteDatos` puntual**:
  - `SolicitudAccesoFuenteDatos` (solicitante admin, `fuente_datos` FK,
    motivo, estado pendiente/aprobada/rechazada, resuelta_por). Se pide
    acceso de "editor" sobre una fuente de datos específica, no sobre toda
    la institución dueña.
  - Al aprobar, se otorga un permiso persistente: `PermisoFuenteDatos`
    (usuario admin ↔ fuente_datos, rol "editor") — no es de un solo uso, y
    puede revocarse.
  - Puede aprobar/rechazar: el `admin` de la institución dueña de esa
    `FuenteDatos` (`FuenteDatos.institucion`), o cualquier `super_admin`.
  - Esto habilita cooperación: varios admins de distintas instituciones
    pueden terminar siendo editores de una misma fuente de datos.
- **Alcance de "gestión" del admin de entidad**: datos (fuentes, proyectos,
  plantillas, metadatos) y usuarios **de su propia institución** por
  defecto, más las `FuenteDatos` puntuales de otras instituciones donde
  tenga `PermisoFuenteDatos` otorgado.

## Lista de migración de admins actuales (confirmada 2026-12-06)

Usuarios con `nivel="admin"` hoy (8 en total):

| ID | Nombre | Institución | Nuevo nivel |
|---|---|---|---|
| 3 | Viviana Bautista | (sin institución) | `super_admin` |
| 9 | colflux-admin | (sin institución) | `super_admin` |
| 7 | Alejandra Diaz | Universidad Javeriana | `admin` (entidad ya resuelta) |
| 6 | Andrea Chaparro | (sin institución) | `admin` (pendiente asignar institución) |
| 1 | daniel | (sin institución) | `admin` (pendiente asignar institución) |
| 5 | Martin Otalora | (sin institución) | `admin` (pendiente asignar institución) |
| 2 | Milena Gonzalez | (sin institución) | `admin` (pendiente asignar institución) |
| 10 | Prueba-Colflux | (sin institución) | `admin` (pendiente asignar institución) |

No se toca la tarea [[subir-nivel-usuarios-reportador]] (bajar a algunos de
estos a `reportador`) — queda igual de pendiente, sin relación con este
cambio.

**Nota:** 6 de los 8 quedan como `admin` sin institución asignada, por lo
que su scope de gestión queda vacío hasta que se les asigne una
`Institucion` — no se resuelve en esta tarea, es trabajo de datos aparte
(asignar `Usuario.institucion` desde `/team`).

## Plan

- [x] Backend: migración que agrega `super_admin` a
      `Usuario.NIVELES_ACCESO`/`NIVEL_CHOICES`
- [x] Backend: migración de datos que sube a Viviana (ID 3) y
      colflux-admin (ID 9) a `super_admin` (ver tabla arriba)
- [x] Backend: modelo `PermisoFuenteDatos` (usuario admin ↔ fuente_datos,
      rol "editor") + migración
- [x] Backend: modelo `SolicitudAccesoFuenteDatos` (solicitante, fuente_datos
      objetivo, motivo, estado, resuelta_por) + migración
- [x] Backend: serializers + `SolicitudAccesoFuenteDatosViewSet`
      (crear/listar propias para admin; listar/resolver las dirigidas a
      fuentes de su institución para el admin dueño o super_admin)
- [x] Backend: `Usuario.puede_gestionar_fuente` +
      `EscrituraFuenteDatosRequiereJurisdiccion` (permission class con
      `has_object_permission`) aplicada a `FuenteDatosViewSet` — un `admin`
      solo puede editar/borrar fuentes de su institución o con
      `PermisoFuenteDatos` otorgado; `super_admin` sin restricción
- [x] Backend: cerrado el hueco de escalada de privilegios que este cambio
      introducía — `UsuarioSerializer.validate_nivel` y
      `SolicitudNivelViewSet.perform_update` exigen que quien asigna/aprueba
      `super_admin` sea a su vez `super_admin` (antes cualquier `admin`
      podía asignar cualquier nivel, y `super_admin` no existía)
- [x] Frontend: distinguir `admin` vs `super_admin` en `useRolActual`
      (`isAdmin` ahora usa cascada, nuevo `isSuperAdmin`)
- [x] Frontend: acción "Pedir acceso de editor" (🔑) en `FuentesTable` para
      cada `FuenteDatos` que no sea de la institución del admin
- [x] Frontend: sección en `/team` (`SolicitudesAccesoFuenteDatosAdmin`)
      para que el admin dueño apruebe/rechace solicitudes sobre sus fuentes
- [x] Backend: `PanelSeguimientoView` (`GET /api/panel-seguimiento/`) —
      por usuario de la jurisdicción del que consulta, sus `FuenteDatos`
      con nombre y estado
- [x] Frontend: `PanelSeguimiento` en `/team`, tabla usuario → fuentes →
      estado
- [x] Verificación end-to-end vía Docker (ver abajo)

## Entregables

- `backend/app/models/datos.py` — `Usuario.NIVELES_ACCESO`/`NIVEL_CHOICES`
  con `super_admin`; `Usuario.puede_gestionar_fuente`; modelos
  `PermisoFuenteDatos`, `SolicitudAccesoFuenteDatos`.
- `backend/app/migrations/0135_...py`, `0136_seed_super_admin.py`.
- `backend/app/api/permisos.py` — `EscrituraFuenteDatosRequiereJurisdiccion`.
- `backend/app/api/datos/views.py` — `FuenteDatosViewSet` usa la permission
  class nueva.
- `backend/app/api/usuario/serializers.py` —
  `SolicitudAccesoFuenteDatosSerializer`, `UsuarioSerializer.validate_nivel`.
- `backend/app/api/usuario/views.py` — `SolicitudAccesoFuenteDatosViewSet`;
  `SolicitudNivelViewSet.perform_update` endurecido.
- `backend/app/api/panel/views.py` — `PanelSeguimientoView`.
- `backend/app/api/urls.py` — rutas `api/solicitudes-acceso-fuente/` y
  `api/panel-seguimiento/`.
- `frontend/src/types/index.ts` — `NivelAcceso` con `super_admin`,
  `SolicitudAccesoFuenteDatos(Payload)`, `PanelSeguimiento*`.
- `frontend/src/hooks/useRolActual.ts` — `isAdmin` en cascada, `isSuperAdmin`.
- `frontend/src/services/solicitudesAccesoFuenteDatos.service.ts`,
  `frontend/src/hooks/useSolicitudesAccesoFuenteDatos.ts`.
- `frontend/src/services/panelSeguimiento.service.ts`,
  `frontend/src/hooks/usePanelSeguimiento.ts`.
- `frontend/src/components/data/FuentesTable.tsx` — botón 🔑 "Pedir acceso
  de editor".
- `frontend/src/components/admin/team/SolicitudesAccesoFuenteDatosAdmin.tsx`,
  `PanelSeguimiento.tsx`, agregados a `pages/Team.tsx`.
- Ajustes menores por el nuevo nivel: `UsuarioDrawer.tsx` (opción
  `super_admin` en el selector), `SolicitarNivelModal.tsx` y
  `SolicitudesNivelAdmin.tsx` (`NOMBRES_NIVEL` completo), `useChat.ts` y
  `BotonDescarga.tsx` (`NIVELES_CON_CARGA`/`NIVELES_CON_DESCARGA` incluyen
  `super_admin`).

## Verificación (2026-12-06)

Vía Docker (`docker compose exec web ...`) contra backend real, usando
`APIRequestFactory` + `force_authenticate` (sin imprimir tokens):

- Migraciones `0135`/`0136` aplicadas sin errores; Viviana (3) y
  colflux-admin (9) quedaron en `super_admin`, el resto de los admin
  siguen en `admin`.
- `daniel` (admin, sin institución) pide acceso a una `FuenteDatos` de una
  institución de prueba ajena a Javeriana → `201`, solicitud `pendiente`.
- `Alejandra Diaz` (admin de Universidad Javeriana, no dueña de esa fuente)
  intenta aprobarla → `404` (queda fuera de su queryset, no puede verla ni
  resolverla).
- `Viviana` (`super_admin`) aprueba la solicitud → `200`, se crea
  `PermisoFuenteDatos` para daniel sobre esa fuente.
- Panel de seguimiento de `daniel` después de la aprobación: ve a
  `Alejandra Diaz` con esa fuente de la institución ajena (jurisdicción
  ampliada por el permiso otorgado).
- `daniel.puede_gestionar_fuente(fuente)` → `True` tras el permiso.
- Un `admin` (`daniel`) intenta `PATCH` el `nivel` de otro usuario a
  `super_admin` vía `UsuarioViewSet` → `400`, rechazado por
  `validate_nivel` ("Solo un super administrador puede asignar este
  nivel."); el nivel del usuario objetivo no cambia.
- `python manage.py check` sin issues; `npx tsc --noEmit` y `npx eslint`
  sin errores en frontend.
- Datos de prueba (institución, fuente, solicitud, permiso) limpiados al
  final del script de verificación.

**No se corrió la app en el navegador** (verificación hecha a nivel de
API/backend y compilación de frontend, no clickeando la UI real).

**Pendiente, fuera de esta tarea:**
- Asignar `Institucion` a los 6 admin que quedaron sin institución (Andrea
  Chaparro, daniel, Martin Otalora, Milena Gonzalez, Prueba-Colflux) — sin
  eso su scope de gestión queda vacío.
- [[subir-nivel-usuarios-reportador]] sigue pendiente sin relación con este
  cambio.
- El resto del gap de [[seguridad-api-backend]] (otros ViewSets siguen
  `AllowAny`) no se tocó — solo se endureció `FuenteDatosViewSet` y
  `UsuarioViewSet.nivel`, que son los puntos que este cambio requería.

## Referencias

- [[solicitud-subir-nivel]] — mismo patrón de solicitud/aprobación aplicado
  a nivel, acá se replica para institución.
- [[seguridad-api-backend]] — gap de permission_classes reales, bloqueante
  para que el scope por institución sea real y no solo de UI.
- `backend/app/models/datos.py` — `Usuario`, `Usuario.NIVELES_ACCESO`,
  `Institucion`.

## Historial

| Fecha | Descripción |
|---|---|
| 2026-12-06 | Se crea la tarea a partir del pedido de separar `admin` (global) en `super_admin` (acceso total) y `admin` (limitado a su institución, con solicitud de permiso cruzado a otro admin). Se acordaron las decisiones de diseño iniciales y se confirmó la lista de migración (Viviana y colflux-admin → `super_admin`, resto queda `admin`). Al revisar el caso real se corrigió el alcance del permiso cruzado: como el equipo de Javeriana gestiona rutinariamente datos cuya entidad dueña es otra institución (`FuenteDatos.institucion` es independiente de `Usuario.institucion`), el permiso no es por institución completa sino por `FuenteDatos` puntual — nuevo modelo `SolicitudAccesoFuenteDatos` + `PermisoFuenteDatos` (rol "editor"), aprobado por el admin dueño de esa fuente o un `super_admin`. Se agregó al alcance un panel de seguimiento (visible para `admin` y `super_admin`) que muestra, por usuario de la jurisdicción del que mira el panel, qué fuentes de datos subió y en qué estado está cada una — la jurisdicción del `admin` es su institución más las fuentes puntuales con `PermisoFuenteDatos` otorgado. Falta implementar. |
