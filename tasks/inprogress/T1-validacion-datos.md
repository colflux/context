# T1 — Validación de datos (módulo de sugerencias de corrección por metodología)

**Prioridad:** Alta (T1)
**Estado:** en curso — backend y frontend de la sugerencia para `fuera_de_vocabulario` implementados, falta probar en vivo contra una carga real
**Creada:** 2026-12-07
**A cargo:** Viviana
**Sesión de Claude Code:** (completar con el link de esta sesión)

## Objetivo

Que la vista tipo Excel (capa bronce) no solo marque qué celdas tienen error,
sino que ofrezca una sugerencia de corrección según el tipo de error (ej. para
`fuera_de_vocabulario`, sugerir el valor del catálogo más parecido al que
escribió la fuente).

## Contexto

Surgió al revisar por qué la vista tipo Excel se demoraba (ver
`tasks/done/rendimiento-fuentes-filtros-fecha.md`). Cada error de celda ya
trae un `"tipo"` discriminador (`nulo_obligatorio`, `tipo_invalido`,
`longitud_excedida`, `fuera_de_vocabulario` — `_validar_columna`,
`backend/app/api/etl/views.py` ~línea 1457-1606).

Al retomar la tarea se encontró que ya existe un mecanismo de corrección
**masiva** (no celda por celda) para columnas con error: el modal
`CorregirMasivoModal.tsx` (se abre desde el badge "⚠ Validación N" de
`BronceTable.tsx`), alimentado por el endpoint
`GET .../bronce/valores-invalidos-columna/` (`valores_invalidos_columna_bronce`,
`backend/app/api/etl/views.py:5822`): agrupa los valores inválidos repetidos
de una columna (ej. 20 filas con "Bogota" sin tilde) y deja que el usuario
escriba el valor correcto una sola vez para todas. Es exactamente donde debe
engancharse la sugerencia — no hace falta tocar `_validar_columna` ni el
modelo `CeldaBronce` para esto.

## Plan

- [x] Decidir con el equipo si esto es prioridad frente a otras cosas del roadmap — retomada explícitamente por la usuaria en esta sesión.
- [x] Definir qué sugerencia aplica a cada `tipo` de error (empezar por `fuera_de_vocabulario`, el más común) — **resuelto, ver diseño abajo.**
- [x] Diseñar cómo se muestra la sugerencia (click para aplicar, etc.) — **resuelto:** no en `BronceTable.tsx` celda por celda, sino como un botón "usar sugerencia" dentro de `CorregirMasivoModal.tsx`, que ya agrupa por valor único.
- [x] Implementar backend: calcular y exponer `sugerencia` en `valores_invalidos_columna_bronce`.
- [x] Implementar frontend: mostrar y aplicar la sugerencia en `CorregirMasivoModal.tsx`.
- [ ] Probar en vivo contra una carga real por cada una de las 4 metodologías
      que hoy tienen subida habilitada (`frontend/src/pages/Participacion.tsx`:
      Flujos, COS, Biomasa, MOM — las 4 con `subidaDisponible: true`), para
      confirmar que la sugerencia aparece y se aplica en cada una antes de
      dar la tarea por cerrada. **Orden acordado con la usuaria: cerrar
      Flujos primero**, y recién después seguir con Biomasa/MOM/COS.
      - [ ] Flujos (primera a cerrar — ver "Plan detallado: cerrar Flujos" abajo)
      - [ ] Biomasa
      - [ ] MOM
      - [ ] COS
- [ ] Evaluar si conviene extender la sugerencia a otros `tipo` de error (`tipo_invalido`/fechas, `longitud_excedida`/truncar) — queda fuera de esta primera entrega.

Nota de alcance: el cálculo de la sugerencia (`_sugerir_valor_catalogo` +
`valores_invalidos_columna_bronce`) es genérico sobre `MapeoColumna`/campo
destino, no depende de la metodología — no se espera tener que tocar código
distinto por cada una. Probar las 4 es para confirmar ese supuesto con datos
reales de cada metodología, no porque la implementación vaya a cambiar.

### Plan detallado: cerrar Flujos

Columnas de la plantilla "Flujos Metadato"/"Flujos Dato" mapeadas a campos
con choices fijas (no FK/catálogo editable) — candidatas ideales para probar
la sugerencia, porque su lista de opciones es estable y conocida de antemano
(`docs/arquitectura/plantilla-metadato-dato-co2-camaras.md`):

| Columna (plantilla) | Campo destino | Opciones válidas (choices) |
|---|---|---|
| `tipo_localizacion` | `Sitio.tipo_localizacion` | Localización exacta, Aproximada a nivel de vereda (centroide DANE), Aproximada a nivel de municipio (centroide IGAC), Inferida |
| `pendiente` | `Sitio.pendiente` | Plano, Ondulado / variable, Valle / fondo, Pendiente suave (<2%), Pendiente media (2–5%), Pendiente significativa (5–10%), Pendiente fuerte (>10%), Cresta / cima |
| `topografia` | `Sitio.topografia` | Cresta / cima, Ladera superior, Ladera media, Ladera inferior, Valle / fondo, Plano |
| `tipo_muestreo` | `UnidadMuestreo.tipo_muestreo` | Probabilístico, No probabilístico |
| `propiedad_tierra` | `Sitio.propiedad_tierra` | Pública, Privada |
| `uso_actual` | `Sitio.uso_actual` | Bosque primario, Bosque secundario, Plantación forestal, Agricultura intensiva, Agricultura tradicional, Pastura, Humedal natural, Humedal intervenido, Área protegida, Sistema agroforestal, Abandonado, Restauración activa |
| `momento` | `SubmuestraGEI.momento` | Inicio, Final |
| `condicion_luz` | `SubmuestraGEI.condicion_luz` | Día, Noche, Noche simulada (cobija) |

Fuera de alcance de la prueba (confirmar que NO aparece sugerencia, por
diseño): `cobertura_CLC`/`CoberturaManual.valor` (texto libre, sin choices)
y cualquier columna numérica/fecha (`tipo_invalido`, no `fuera_de_vocabulario`).

**Pasos:**

1. Preparar un archivo de prueba (copia del real ya usado en sesiones
   anteriores, `backend/data/LECC_BD_IDEAM_FLUJOS_ACTUAL Copy.xlsx`, o uno
   sintético nuevo) introduciendo a propósito 2-3 variantes con error en
   columnas de la tabla de arriba — ej. "Publica" (sin tilde) en
   `propiedad_tierra`, "Dia" en `condicion_luz`, "no probabilistico" en
   `tipo_muestreo` — para tener un caso esperable de qué sugerencia debería
   salir.
2. Pedir autorización explícita antes de escribir en el entorno compartido
   (mismo criterio ya usado en sesiones previas de `rediseno-carga-flujos-co2-staging-bronce.md`):
   crear una fuente/proyecto temporal (`TEST-...`), subir el archivo, correr
   `procesarBronce`.
3. Abrir la vista tipo Excel (`/etl/upload-bronce`), confirmar que las
   columnas con el valor inventado muestran el badge "⚠ Validación N".
4. Click en el badge → `CorregirMasivoModal` → confirmar que aparece el
   botón "💡 Usar sugerencia: "X"" con el valor correcto esperado, que
   rellena el input, y que "Corregir" aplica/revalida sin error.
5. Confirmar el caso negativo: en `cobertura_CLC` (texto libre) no debe
   aparecer el botón de sugerencia.
6. Confirmar el caso borde: un valor inválido sin ningún parecido cercano
   (ej. basura aleatoria) no debe mostrar botón, y el flujo normal de
   corrección manual (escribir el valor) sigue funcionando igual que antes.
7. Limpiar todos los datos de prueba (fuente/proyecto/carga/filas/celdas)
   al terminar, con confirmación explícita antes de borrar.
8. Si todo lo anterior pasa: marcar "Flujos" como cerrado en el checklist de
   arriba y recién ahí pasar a Biomasa con el mismo procedimiento (ajustando
   la tabla de columnas/choices al diccionario de datos de cada
   metodología).

### Diseño resuelto

**Por qué NO extraer `_validar_columna` a un módulo propio (se descarta ese
punto del plan original):** la sugerencia de catálogo no necesita leer nada
que `_validar_columna` calcule en el momento de validar — el modal de
corrección masiva ya corre *después*, sobre `CeldaBronce` ya persistidas con
su `error`, y puede recalcular las choices del campo destino consultando
`MapeoColumna` directamente. Separar el módulo seguiría siendo válido como
limpieza de código (la función es larga y está mezclada con el resto de
`views.py`), pero no es un prerrequisito de esta funcionalidad — se saca del
plan para no inflar el alcance; si se retoma, que sea como tarea de
refactor aparte.

**Dónde calcular la sugerencia:** en `valores_invalidos_columna_bronce`
(`backend/app/api/etl/views.py:5822`), por cada valor único inválido de la
columna:
1. Buscar el `MapeoColumna` de `(carga, hoja, columna)` para obtener
   `modelo_destino`/`campo_destino`.
2. Obtener las choices efectivas del campo con `_choices_de_campo` (ya
   existente, línea 1310) — cubre tanto `choices` de Django como FKs
   resueltas por instancias existentes (`fk_choices`).
3. Si hay choices, `difflib.get_close_matches(valor, opciones, n=1,
   cutoff=0.5)` — mismo patrón ya usado en el código para sugerencias no
   vinculantes (ver `_sugerir_hora`, línea 1322, que documenta explícitamente
   "no se aplica automáticamente, el usuario la confirma o corrige").
4. Si no hay choices (columna no mapeada, o mapeada a un campo libre como
   `CoberturaManual.valor`) o no hay match suficientemente cercano,
   `sugerencia: null` — el frontend no muestra el botón.

Nueva función `_sugerir_valor_catalogo(valor, opciones)` en `views.py`, junto
a `_sugerir_hora` (mismo criterio de ubicación: helpers de sugerencia no
vinculante).

**Respuesta de la API:** se agrega `"sugerencia": str | None` a cada entrada
de `valores` en la respuesta de `valores_invalidos_columna_bronce` (hoy solo
trae `valor`/`total`/`mensaje`).

**Frontend:** `ValorInvalidoConteo` (`frontend/src/types/index.ts`) gana el
campo `sugerencia: string | null`. En `CorregirMasivoModal.tsx`, cuando
`v.sugerencia` no es null, se muestra un botón/chip junto al input
("💡 Usar "{sugerencia}"") que rellena `correcciones[clave]` con ese valor —
el usuario sigue confirmando con el botón "Corregir" existente, la sugerencia
nunca se aplica sola.

## Entregables

**Backend** (`backend/app/api/etl/views.py`):
- `_sugerir_valor_catalogo(valor, opciones)` — junto a `_sugerir_hora`, usa
  `difflib.get_close_matches` (cutoff 0.5) para proponer la opción de
  catálogo más parecida, sin aplicarla.
- `valores_invalidos_columna_bronce`: busca el `MapeoColumna` de la columna
  (si existe y no es `CoberturaManual.valor`, que es texto libre), obtiene
  sus choices con `_choices_de_campo` ya existente, y agrega `"sugerencia"`
  a cada valor único inválido de la respuesta.
- `python manage.py check` limpio.

**Frontend**:
- `ValorInvalidoConteo` (`frontend/src/types/index.ts`) — campo nuevo
  `sugerencia: string | null`.
- `CorregirMasivoModal.tsx` — botón "💡 Usar sugerencia: "X"" que rellena el
  input de corrección con el valor sugerido; el usuario sigue confirmando
  con el botón "Corregir" existente.
- `npx tsc --noEmit` y `npx eslint` limpios.

**Pendiente:** probar en vivo contra una carga real con una columna mapeada
a un campo con choices/FK (ej. cobertura/clasificación) para confirmar que
la sugerencia aparece y se aplica correctamente — no se hizo en esta sesión
(requeriría datos de prueba en el entorno compartido, no autorizado todavía
para esta tarea).

## Referencias

- [Reglas de validación de datos por atributo, metodología y tipo](../../docs/arquitectura/reglas-validacion-datos.html)
  — documento HTML (estética COLFLUX) con las 4 reglas genéricas del motor
  (`nulo_obligatorio`, `tipo_invalido`, `longitud_excedida`, `fuera_de_vocabulario`)
  aplicadas atributo por atributo a Metadato/Dato de Flujos, Biomasa, MOM y COS —
  construido a partir de las 4 plantillas `plantilla-metadato-dato-*.md`.
- [F11 — Flujo de validación/moderación de datos + semáforo de calidad](../../docs/requisitos/funcionalidades/datos-y-carga/f11-validacion-semaforo-calidad.md)
  — funcionalidad del catálogo a la que pertenece esta tarea (categoría "Datos
  y Carga"). F11 pedía un estado "Publicado"/"Pendiente de Validación" +
  semáforo de calidad a nivel de *registro individual* ya promovido; esta
  tarea cubre un escalón antes: validación/sugerencia por fila y celda en la
  capa bronce (`FilaBronce.estado`, `CeldaBronce.error`), previo a que el
  dato llegue al modelo estructurado. Sigue faltando para cerrar F11 del
  todo: el semáforo visual sobre el dato ya promovido/publicado, y definir
  quién aprueba un registro individual (hoy el único rol de aprobación es
  `validado_por` a nivel de carga completa).
- `backend/app/api/etl/views.py`:
  - `_validar_columna` (~línea 1457-1606) — origen del `tipo` de error, no se modifica en esta entrega.
  - `_choices_de_campo` (línea 1310), `_sugerir_hora` (línea 1322) — helpers reusados/patrón a seguir.
  - `valores_invalidos_columna_bronce` (línea 5822) — donde se agrega la sugerencia.
  - `corregir_columna_bronce_masivo` (línea ~5859) — endpoint que aplica la corrección elegida, sin cambios.
- `frontend/src/components/etl-datos/CorregirMasivoModal.tsx` — modal donde se muestra/aplica la sugerencia.
- `frontend/src/components/etl-datos/BronceTable.tsx` — dispara el modal desde el badge "⚠ Validación N", sin cambios directos.
- `tasks/inprogress/rediseno-carga-flujos-co2-staging-bronce.md` — diseño original de la capa bronce y del modal de corrección masiva.
- `tasks/done/rendimiento-fuentes-filtros-fecha.md` — contexto de dónde salió la idea.

## Historial

| Fecha | Descripción |
|---|---|
| 2026-12-07 | Se crea la tarea a partir de una pregunta exploratoria durante el diagnóstico de lentitud de la Vista tipo Excel. Sin empezar, pendiente de decidir prioridad. |
| 2026-12-20 | Retomada. Diseño cerrado: se descarta extraer `_validar_columna` a un módulo propio (no hace falta para esta funcionalidad); la sugerencia se calcula en `valores_invalidos_columna_bronce` usando las choices del campo destino (`_choices_de_campo`) + `difflib.get_close_matches`, siguiendo el mismo patrón de "sugerencia no vinculante" que ya usa `_sugerir_hora`. Se muestra como botón para rellenar el input en `CorregirMasivoModal.tsx` (el modal de corrección masiva ya existente), no celda por celda en `BronceTable.tsx`. Empezando implementación. |
| 2026-12-21 | La usuaria aclara el alcance de la prueba en vivo pendiente: la plataforma ya tiene 4 metodologías con subida habilitada (Flujos, COS, Biomasa, MOM — confirmado en `Participacion.tsx`), y la idea es validar la sugerencia contra una carga real de cada una antes de cerrar la tarea, **empezando por Flujos**. El plan se actualiza con ese desglose y orden; la implementación en sí (backend/frontend) no cambia porque es genérica sobre `MapeoColumna`, no depende de la metodología. |
| 2026-12-21 | Renombrada la tarea a `T1-validacion-datos.md` (pedido explícito de la usuaria: alta prioridad, tag T1) — mismo contenido, nuevo nombre de archivo y campo `Prioridad: Alta (T1)` agregado. Se arma el plan detallado para cerrar Flujos primero: tabla de columnas de la plantilla con choices fijas (`tipo_localizacion`/`pendiente`/`topografia`/`tipo_muestreo`/`propiedad_tierra`/`uso_actual`/`momento`/`condicion_luz`, de `docs/arquitectura/plantilla-metadato-dato-co2-camaras.md`) como candidatas a probar la sugerencia, más los 8 pasos de la prueba en vivo (archivo con errores a propósito, caso negativo con `cobertura_CLC` texto libre, caso borde sin match cercano, limpieza de datos de prueba). Sin ejecutar todavía — queda pendiente de autorización para escribir en el entorno compartido. |
| 2026-12-22 | Se agregó la opción "Dejar vacío (null)" en `CorregirMasivoModal.tsx` para valores que no se pueden convertir a número (ej. "na" en `soil_temp`); reventaba con HTTP 500 porque `_aplicar_ediciones_bronce` asignaba `""` literal en el DataFrame — corregido asignando `None`. El bug persistió después del fix porque `backend-web-1` corre gunicorn sin `--reload` (bind mount actualiza el archivo pero no los workers en memoria) — hubo que reiniciar el contenedor; si vuelve a reportarse un 500 ya "arreglado", revisar primero si el contenedor necesita reinicio. Confirmado con datos reales de la carga 395 (41 celdas `air_temp='na'`, 1431 filas promovidas sin error). Se agregó también una gráfica de distribución (histograma para numéricos, barras por valor para categóricos) dentro del mismo modal, reutilizando el endpoint `valores_columna_bronce` ya existente. Y un endpoint nuevo `puntos_geograficos_bronce` + componente `BronceMapaPuntos.tsx` que pinta en un mapa (maplibre) las coordenadas `latitud`/`longitud` ya cargadas en bronce, arriba de la "vista tipo Excel" en `EtlUploadBronce.tsx` — útil para ver geográficamente qué se está importando antes de promover. Nada de esto toca el tema central de T1 (sugerencias `fuera_de_vocabulario`); la prueba en vivo de Flujos sigue pendiente de autorización. |
