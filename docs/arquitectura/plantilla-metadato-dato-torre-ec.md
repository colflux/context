# Plantilla de metadato para torre EC (eddy covariance)

**Estado:** diseño inicial, relevamiento hecho contra el documento real del equipo de
campo — pendiente de implementar y de validar con el equipo.

Repite el ejercicio de diseño ya hecho para Flujos CO2/CH4
([plantilla-metadato-dato-co2-camaras.md](plantilla-metadato-dato-co2-camaras.md)),
Biomasa, COS y MOM, pero para torre EC. A diferencia de esas metodologías, acá **el
dato ya se puede cargar** (`importar_torre`, `backend/app/api/etl/views.py:738`) — lo
que falta es la plantilla de **metadato** para crear/editar la torre en sí (hoy solo
se puede desde `/admin`).

Punto de partida: `Formato_campo_metadatos_Torres.docx`
(`files/objetivo2/bibliografia/TorresEC/`), guía de diligenciamiento de metadatos para
torres EC escrita por el equipo de campo, con la lista completa de atributos y su
vocabulario estandarizado (listas cerradas).

## Hoja "Torre EC - Metadato" (relevamiento)

| Campo (guía de campo) | Tipo | Descripción | Entidad.atributo (modelo COLFLUX) | Estado |
|---|---|---|---|---|
| nombre_proyecto | Texto | Nombre del proyecto. | Proyecto.nombre | ✅ existe |
| codigo_proyecto | Código | Identificador interno/oficial del proyecto. | — | ❌ no existe (`Proyecto` no tiene campo de código, solo `nombre`) |
| codigo_metadatos | Código | Código único del registro de metadatos. | — | ⚠️ mismo rol que `UnidadMuestreo.codigo_metadato` en las otras metodologías, pero torre EC no cuelga de `UnidadMuestreo` (ver nota 1) |
| region_natural | Lista | Región natural (Andes/Orinoquía/Amazonas/Caribe/Pacífico). | Region.nombre | ✅ existe (vía Sitio→Vereda→Municipio→Departamento→Region), catálogo ya tiene exactamente esos 5 valores + Insular |
| departamento | Lista | Departamento del sitio. | Departamento.nombre | ✅ existe |
| sitio | Código/nombre | Nombre o código del sitio de monitoreo. | Sitio.nombre | ✅ existe |
| parcela | Texto | Identificador de la parcela. | — | ❌ no existe para torre — `TorreEc` cuelga de `Sitio` directo, sin concepto de parcela/unidad de muestreo (ver nota 1) |
| altitud | Decimal (m.s.n.m.) | Elevación de la parcela. | Sitio.altitud | ✅ existe |
| latitud / longitud | Decimal | Coordenadas de la parcela. | Sitio.latitud / Sitio.longitud | ✅ existe |
| sistema_referencia | Lista/EPSG | Sistema de coordenadas. | SistemaReferencia.nombre | ✅ existe (EPSG:4326/4686/4674 ya en catálogo) |
| pendiente | Lista | Inclinación del terreno. | Sitio.pendiente | ✅ existe (mismos 7 valores) |
| topografia | Lista | Posición topográfica. | Sitio.topografia | ✅ existe (mismos 6 valores) |
| sitio_urbano_cercano | Texto | Municipio/centro poblado más cercano. | — | ❌ no existe (`Sitio` no tiene este campo; distinto de `Municipio` del sitio mismo) |
| cobertura_CLC | Lista (CLC nivel 4) | Categoría Corine Land Cover. | ValorClasificacionTipo.valor (tipo=CLC) | ⚠️ catálogo existe, pero cuelga de `UnidadMuestreo` vía `CoberturaManual` — torre no tiene esa unidad intermedia (nota 1) |
| cobertura_nom_comun | Texto | Nombre común/local de la cobertura. | ValorClasificacionTipo.valor (tipo=Vegetación funcional) o campo libre | ⚠️ idem, mismo problema de ancla |
| clima_koeppen | Lista | Clasificación climática Köppen. | — | ❌ no existe ningún catálogo de clima en el modelo actual |
| tipo_disturbio | Lista | Disturbio principal del sitio. | ValorClasificacionTipo.valor (tipo=Disturbio) | ⚠️ catálogo existe, cuelga de `UnidadMuestreo` vía `DisturbioManual` (nota 1) |
| anios_disturbio | Número | Años que duró/lleva el disturbio. | DisturbioManual.anios_disturbio | ⚠️ idem |
| anios_desde_fin_disturbio | Número | Años desde que terminó el disturbio. | DisturbioManual.anios_desde_fin | ⚠️ idem |
| uso_actual | Lista | Uso actual del suelo. | Sitio.uso_actual | ✅ existe (mismos 12 valores) |
| estado_actual | Lista | Condición ecológica actual del sitio. | DisturbioManual.estado_actual | ⚠️ el catálogo de 8 valores coincide exactamente con `DisturbioManual.ESTADO_CHOICES`, pero de nuevo cuelga de `UnidadMuestreo` (nota 1) |
| propiedad_tierra | Lista | Pública/privada. | Sitio.propiedad_tierra | ✅ existe |
| modelo_anemometro / serial_anemometro | Texto / Código | Anemómetro sónico 3D. | Equipo.modelo / Equipo.serial | ⚠️ `Equipo` genérico ya existe, pero `TorreEc` solo tiene un slot (`equipo_principal`) — faltan 8 slots con rol (nota 2) |
| modelo_anal_co2 / serial_anal_co2 | Texto / Código | Analizador de CO₂. | Equipo.modelo / Equipo.serial | ⚠️ idem |
| modelo_anal_ch4 / serial_anal_ch4 | Texto / Código | Analizador de CH₄. | Equipo.modelo / Equipo.serial | ⚠️ idem |
| modelo_adquisicion / serial_adquisicion | Texto / Código | Sistema de adquisición de datos. | Equipo.modelo / Equipo.serial | ⚠️ idem |
| modelo_retencion / serial_retencion | Texto / Código | Sistema de retención/almacenamiento. | Equipo.modelo / Equipo.serial | ⚠️ idem |
| modelo_procesamiento / serial_procesamiento | Texto / Código | Sistema de procesamiento de datos. | Equipo.modelo / Equipo.serial | ⚠️ idem |
| modelo_biomet / serial_biomet | Texto / Código | Sistema biometeorológico. | Equipo.modelo / Equipo.serial | ⚠️ idem |
| modelo_estacion_complementaria / serial_estacion_complementaria | Texto / Código | Estación meteorológica complementaria. | Equipo.modelo / Equipo.serial | ⚠️ idem |
| Fuente (energía) | Lista | Panel solar / red eléctrica / generador / sistema híbrido / otra. | TorreFuenteEnergia.tipo_fuente | ⚠️ catálogo actual (`FUENTE_CHOICES`) no coincide: tiene `generador_metanol`/`generador_gasolina`/`solar_mas_generador`/`otro`, la guía pide `Panel_solar`/`Red_electrica`/`Generador`/`Sistema_hibrido`/`Otra` — hay que reconciliar (nota 3) |
| numero_unidades_recepcion | Número | Unidades de recepción. | TorreFuenteEnergia.numero_unidades_recepcion | ✅ existe |
| numero_unidades_almacenamiento | Número | Unidades de almacenamiento. | TorreFuenteEnergia.numero_unidades_almacenamiento | ✅ existe |
| sistema_puestatierra | Sí/No | Sistema de puesta a tierra. | TorreFuenteEnergia.sistema_puesta_tierra | ✅ existe |
| fecha_instalacion | Fecha | Fecha de instalación de la torre. | TorreEc.fecha_instalacion | ✅ existe |
| UTC | Texto | Zona horaria UTC. | TorreEc.utc | ✅ existe |
| altura_canopy | Decimal (m) | Altura del dosel. | TorreEc.altura_canopy | ✅ existe |
| frecuencia_adquisicion | Decimal (Hz) | Frecuencia de adquisición. | TorreEc.frecuencia_adquisicion | ✅ existe |
| altura_anemometro | Decimal (m) | Altura de instalación del anemómetro. | TorreEc.altura_anemometro | ✅ existe |
| north_offset | Decimal (°) | Desviación angular respecto al norte. | TorreEc.north_offset | ✅ existe |
| altura_torre | Decimal (m) | Altura total de la torre. | TorreEc.altura_torre | ✅ existe |
| longitud_tubo_sensor_co2 | Decimal (cm) | Longitud del tubo del sensor CO₂. | TorreEc.longitud_tubo_sensor_co2 | ✅ existe (directo en `TorreEc`, redundante con `ConfiguracionSensorGas.longitud_tubo` cuando gas=CO2 — ver nota 4) |
| diametro_tubo_sensor_co2 | Decimal (mm) | Diámetro del tubo del sensor CO₂. | TorreEc.diametro_tubo_sensor_co2 | ✅ existe (mismo caso) |
| separacion_norte_sur_co2 / separacion_este_oeste_co2 / separacion_vertical_co2 | Decimal (cm) | Separación anemómetro↔sensor CO₂. | ConfiguracionSensorGas.separacion_* (gas=CO2) | ✅ existe |
| separacion_norte_sur_ch4 / separacion_este_oeste_ch4 / separacion_vertical_ch4 | Decimal (cm) | Separación anemómetro↔sensor CH₄. | ConfiguracionSensorGas.separacion_* (gas=CH4) | ✅ existe |

**Resumen:** de ~40 atributos relevados, 20 ya tienen campo directo en el modelo
(`Sitio`, `TorreEc`, `TorreFuenteEnergia`, `ConfiguracionSensorGas`, geografía), 5 no
existen en ningún lado (`codigo_proyecto`, `sitio_urbano_cercano`, `clima_koeppen`, y
los dos de la nota 1 sin ancla), 8 pares modelo/serial de equipo necesitan rediseño
(nota 2), y 5 (cobertura/disturbio/estado_actual) existen como catálogo pero no tienen
dónde colgar para una torre (nota 1).

## Notas abiertas (sin resolver, para decidir antes de implementar)

1. **Torre EC no tiene `UnidadMuestreo`.** `cobertura_CLC`, `tipo_disturbio`,
   `anios_disturbio`, `anios_desde_fin_disturbio`, `estado_actual`, `codigo_metadatos`
   y `parcela` dependen todos de `UnidadMuestreo` en las demás metodologías
   (`CoberturaManual`/`DisturbioManual`/`UnidadMuestreo.codigo_metadato`), pero
   `TorreEc` cuelga directo de `Sitio`. Dos opciones: (a) darle a `TorreEc` su propia
   `UnidadMuestreo` (1:1), reutilizando todo el catálogo ya construido sin duplicar
   nada; (b) agregar estos campos sueltos directo a `TorreEc`/`Sitio`, duplicando el
   patrón. (a) es más consistente con el resto del modelo — recomendado, pero afecta
   el esquema y hay que validarlo con el equipo de backend.
2. **8 pares modelo/serial de equipo, un solo slot en `TorreEc`.** La guía espera
   anemómetro + analizador CO₂ + analizador CH₄ + adquisición + retención +
   procesamiento + biomet + estación complementaria, cada uno con su propio
   modelo/serial — hoy `TorreEc.equipo_principal` es un único FK genérico a `Equipo`.
   Hace falta una tabla intermedia (`TorreEquipo`: FK a `TorreEc` + FK a `Equipo` +
   `rol` con choices de estas 8 categorías) en vez de 8 FKs sueltos en `TorreEc`, para
   no repetir el patrón 8 veces y poder agregar roles nuevos sin migración.
3. **Catálogo de `Fuente` de energía no coincide.** `TorreFuenteEnergia.FUENTE_CHOICES`
   actual (`generador_metanol`/`generador_gasolina`/`solar_mas_generador`/`otro`) es
   más granular en generadores pero no tiene paneles solares puros ni red eléctrica,
   mientras la guía pide `Panel_solar`/`Red_electrica`/`Generador`/`Sistema_hibrido`/
   `Otra`. Hay que decidir si se reemplaza el catálogo (riesgo: perder granularidad del
   tipo de generador) o se mapean los valores de la guía a los actuales más cercanos.
4. **Redundancia tubo CO₂:** `TorreEc.longitud_tubo_sensor_co2`/`diametro_tubo_sensor_co2`
   duplican lo que ya cubre `ConfiguracionSensorGas.longitud_tubo`/`diametro_tubo`
   cuando `gas=CO2` — mismo patrón de redundancia histórica ya visto en COS
   (`Suelo IPCC` vs. `tipo_de_suelo`). Candidato a deprecar en `TorreEc` una vez se
   confirme que `ConfiguracionSensorGas` siempre tiene la fila de CO₂ poblada.

## Pendiente

- Validar con el equipo de campo/backend las 4 notas abiertas antes de tocar modelos.
- Revisar `Anexo 03. Formatos de adquisición de datos en campo.docx` (mismo directorio)
  por si trae más contexto sobre cómo se recolecta este metadato en campo.
- Diseñar la plantilla descargable Metadato (no hay hoja "Dato" propia: el dato de
  torre ya se sube por `importar_torre`, separado de este metadato) y el formulario de
  autoservicio en `/reportar` para crear/editar una `TorreEc` sin pasar por `/admin`.

## Referencias

- [[revisar-metadata-torres-eddy]] — tarea que originó este documento.
- `files/objetivo2/bibliografia/TorresEC/Formato_campo_metadatos_Torres.docx` — fuente del relevamiento.
- `backend/app/models/torre.py` — `TorreEc`, `ConfiguracionSensorGas`, `TorreFuenteEnergia`.
- `backend/app/models/sitio.py` — `Sitio`.
- `backend/app/models/cobertura.py` — `CoberturaManual`, `DisturbioManual`.
- [plantilla-metadato-dato-cos.md](plantilla-metadato-dato-cos.md) — mismo patrón de relevamiento, modelo a seguir en estructura.
