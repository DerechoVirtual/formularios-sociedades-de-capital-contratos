# Sociedades de capital: constitución, capital, administradores y cuentas — Contratos y pactos

> Plugin `formularios-sociedades-de-capital-contratos` · **10 formularios** · normativa revisada el 25-11-2026 · requiere Jurisprudenciator

## Para qué sirve

Para el día a día societario de las SL y SA fuera de las juntas: constitución y estatutos, nombramiento, cese y renuncia de administradores, poderes, aumentos y reducciones de capital, transmisión de participaciones y acciones, cuentas anuales y auditor, disolución y liquidación, y los escritos al Registro Mercantil. Las juntas y actas están en `formularios-juntas-y-actas-de-sociedades`.

Esta parte reúne: **Contratos y pactos**.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el documento en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del documento (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el documento con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/formularios-sociedades-de-capital-contratos:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de usarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/formularios-sociedades-de-capital-contratos
/plugin install formularios-sociedades-de-capital-contratos@formularios-sociedades-de-capital-contratos
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/formularios-sociedades-de-capital-contratos`.

## Otras partes de esta colección

Los formularios de «Sociedades de capital: constitución, capital, administradores y cuentas» están repartidos en varios plugins. Instala los que necesites:

- [formularios-sociedades-de-capital](https://github.com/DerechoVirtual/formularios-sociedades-de-capital): Demandas y solicitudes, Contestaciones y oposiciones, Escritos de trámite y Comunicaciones y cartas
- [formularios-sociedades-de-capital-actas-1](https://github.com/DerechoVirtual/formularios-sociedades-de-capital-actas-1): Actas, estatutos y escrituras I
- [formularios-sociedades-de-capital-actas-2](https://github.com/DerechoVirtual/formularios-sociedades-de-capital-actas-2): Actas, estatutos y escrituras II

## Formularios

Este plugin trae 10 formularios. La lista completa, con el código y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/formularios-sociedades-de-capital-contratos:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
