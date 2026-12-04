---
name: indice
description: "Índice de los 20 formularios de Alquileres y desahucios — Contratos y pactos I. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Alquileres y desahucios — Contratos y pactos I: índice de formularios

> Plugin `formularios-alquileres-y-desahucios-contratos-1` · 20 formularios · normativa revisada el 25-11-2026.

## Qué es

Para los arrendamientos urbanos y rústicos: contratos de vivienda y de local, cesión y subarriendo, actualización de renta, obras, fianza, requerimientos y burofaxes, desahucio por impago, por expiración del plazo y por precario, y reclamación de rentas.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-alquileres-y-desahucios-contratos-1:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-alquileres-y-desahucios`: Demandas y solicitudes I
- `formularios-alquileres-y-desahucios-demandas-2`: Demandas y solicitudes II
- `formularios-alquileres-y-desahucios-demandas-3`: Demandas y solicitudes III
- `formularios-alquileres-y-desahucios-contestaciones-y-tramite`: Contestaciones y oposiciones y Escritos de trámite
- `formularios-alquileres-y-desahucios-comunicaciones`: Comunicaciones y cartas
- `formularios-alquileres-y-desahucios-contratos-2`: Contratos y pactos II

### Contratos, pactos y cláusulas (20)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0495 | Contrato de arrendamiento de local de negocio, dentro o fuera de centro comercial | `contrato-arrendamiento-local-negocio-dentro-fuera-civ-0495` |
| CIV-0497 | Acuerdo de resolución del contrato de arrendamiento de local de negocio | `acuerdo-resolucion-contrato-arrendamiento-local-negocio-civ-0497` |
| CIV-0498 | Contrato de alquiler de finca para la celebración de eventos | `contrato-alquiler-finca-celebracion-eventos-civ-0498` |
| CIV-0500 | Contrato de arrendamiento de local para uso distinto del de vivienda | `contrato-arrendamiento-local-uso-distinto-vivienda-civ-0500` |
| CIV-0501 | Contrato de alquiler de maquinaria | `contrato-alquiler-maquinaria-civ-0501` |
| CIV-0504 | Contrato de arrendamiento de local u otro inmueble para uso distinto del de vivienda | `contrato-arrendamiento-local-u-otro-inmueble-uso-civ-0504` |
| CIV-0512 | Cláusula de arrendamiento de vivienda que fija indemnización si el inquilino desiste del contrato | `clausula-arrendamiento-vivienda-fija-indemnizacion-si-civ-0512` |
| CIV-0514 | Contrato de arrendamiento con resolución por impago previo requerimiento en el domicilio registral | `contrato-arrendamiento-resolucion-impago-previo-civ-0514` |
| CIV-0519 | Contrato de arrendamiento de nave industrial con facultad de subarrendar | `contrato-arrendamiento-nave-industrial-facultad-civ-0519` |
| CIV-0528 | Cláusula que excluye la subrogación por fallecimiento del arrendatario en el alquiler de vivienda | `clausula-excluye-subrogacion-fallecimiento-civ-0528` |
| CIV-0531 | Contrato de arrendamiento de la vivienda del portero | `contrato-arrendamiento-vivienda-portero-civ-0531` |
| CIV-0536 | Contrato de arrendamiento de un corner en centro comercial con prohibición de cesión y subarriendo | `contrato-arrendamiento-corner-centro-comercial-civ-0536` |
| CIV-0545 | Contrato de aparcería de finca rústica | `contrato-aparceria-finca-rustica-civ-0545` |
| CIV-0547 | Contrato de aparcería de tipo asociativo | `contrato-aparceria-tipo-asociativo-civ-0547` |
| CIV-0573 | Contrato de arrendamiento de plaza de garaje o aparcamiento subterráneo | `contrato-arrendamiento-plaza-garaje-aparcamiento-civ-0573` |
| CIV-0574 | Contrato de arrendamiento de finca rústica para uso agrícola | `contrato-arrendamiento-finca-rustica-uso-agricola-civ-0574` |
| CIV-0592 | Cláusulas de revisión y modificación de la renta en contratos de arrendamiento urbano | `clausulas-revision-modificacion-renta-contratos-civ-0592` |
| CIV-2406 | Contrato de arrendamiento de cosa con duración anual prorrogable | `contrato-arrendamiento-cosa-duracion-anual-prorrogable-civ-2406` |
| CIV-2407 | Contrato de alquiler de plaza de garaje sujeto al Código Civil | `contrato-alquiler-plaza-garaje-sujeto-codigo-civil-civ-2407` |
| CIV-2416 | Contrato de arrendamiento de local para uso distinto de vivienda con opción de compra | `contrato-arrendamiento-local-uso-distinto-vivienda-civ-2416` |
