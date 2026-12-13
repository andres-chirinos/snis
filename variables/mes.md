---
type: Variable
title: "Mes (`mes`)"
description: "Definición semántica Contract-First del mes calendario de notificación (1 a 12) en los formularios mensuales del SNIS."
resource: "/datos/servicios/consultas/consulta_externa/datapackage.json#datos/mes"
status: stable
tags:
  - snis
  - variable
  - tiempo
  - servicios
  - "TLP:CLEAR"
sources:
  - id: contrato-consulta-externa
    resource: "/datos/servicios/consultas/consulta_externa/datapackage.json"
    title: "Data Package de Consulta externa"
  - id: catalogo-datos
    resource: "/datos/README.md"
    title: "Catálogo y convenciones de lectura de los datos del SNIS"
generated:
  by: "antigravity/odkn-v0.4"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  relations:
    - predicate: skos:related
      path: /rules/formularios_301_302.md
---

# Mes (`mes`)

Identifica el mes calendario (`1` a `12`) al que corresponde el reporte en los formularios mensuales del SNIS: producción de servicios (`301`, `301a` y `301b`) y vigilancia mensual de enfermedades no transmisibles y factores de riesgo (`302b`).[^catalogo-datos]

## Semántica y alcance

- El tipo físico y las restricciones del campo se definen exclusivamente en los contratos `datapackage.json` de los datasets mensuales, como [Consulta externa](../datos/servicios/consultas/consulta_externa/readme.md).[^contrato-consulta-externa]
- En datasets que integran un periodo semanal y otro mensual (ver [Separación de formularios 301/301a/301b y 302/302a/302b](../rules/formularios_301_302.md)), `mes` coexiste con `semana` y queda nulo en las filas de origen semanal.[^catalogo-datos]

[^contrato-consulta-externa]: Contrato Frictionless Data Package de referencia en [datos/servicios/consultas/consulta_externa/datapackage.json](../datos/servicios/consultas/consulta_externa/datapackage.json).
[^catalogo-datos]: Sección «Tiempo» en [datos/README.md](../datos/README.md).
