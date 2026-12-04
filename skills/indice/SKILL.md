---
name: indice
description: "Índice de los 10 formularios de Sociedades de capital: constitución, capital, administradores y cuentas — Contratos y pactos. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Sociedades de capital: constitución, capital, administradores y cuentas — Contratos y pactos: índice de formularios

> Plugin `formularios-sociedades-de-capital-contratos` · 10 formularios · normativa revisada el 25-11-2026.

## Qué es

Para el día a día societario de las SL y SA fuera de las juntas: constitución y estatutos, nombramiento, cese y renuncia de administradores, poderes, aumentos y reducciones de capital, transmisión de participaciones y acciones, cuentas anuales y auditor, disolución y liquidación, y los escritos al Registro Mercantil. Las juntas y actas están en `formularios-juntas-y-actas-de-sociedades`.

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

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-sociedades-de-capital-contratos:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-sociedades-de-capital`: Demandas y solicitudes, Contestaciones y oposiciones, Escritos de trámite y Comunicaciones y cartas
- `formularios-sociedades-de-capital-actas-1`: Actas, estatutos y escrituras I
- `formularios-sociedades-de-capital-actas-2`: Actas, estatutos y escrituras II

### Contratos, pactos y cláusulas (10)

| Código | Formulario | Skill |
|---|---|---|
| MER-0009 | Pacto de socios (modelo) | `pacto-socios-modelo-mer-0009` |
| MER-0013 | Contrato de compraventa de acciones o participaciones sociales (SPA) | `contrato-compraventa-acciones-participaciones-sociales-mer-0013` |
| MER-0017 | Pacto parasocial para la constitución de una sociedad | `pacto-parasocial-constitucion-sociedad-mer-0017` |
| MER-0042 | Contrato de inversión entre la sociedad y business angels | `contrato-inversion-entre-sociedad-business-angels-mer-0042` |
| MER-0043 | Carta de intenciones de inversión con business angels | `carta-intenciones-inversion-business-angels-mer-0043` |
| MER-0044 | Acuerdo de gestión entre red de business angels, inversor y emprendedor | `acuerdo-gestion-entre-red-business-angels-inversor-mer-0044` |
| MER-0046 | Compraventa de acciones de una sociedad (contrato) | `compraventa-acciones-sociedad-contrato-mer-0046` |
| MER-0050 | Contrato con el consejero delegado de una SL (art. 249.3 LSC) | `contrato-consejero-delegado-sl-art-249-3-lsc-mer-0050` |
| MER-0145 | Compraventa de acciones nominativas entre personas físicas (contrato) | `compraventa-acciones-nominativas-entre-personas-mer-0145` |
| MER-0199 | Contrato de venta de participaciones de una sociedad limitada | `contrato-venta-participaciones-sociedad-limitada-mer-0199` |
