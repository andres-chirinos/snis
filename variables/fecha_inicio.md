---
type: Variable
title: "Fecha de inicio del periodo (`fecha_inicio`)"
description: "Definición semántica Contract-First de la fecha calendario correspondiente al primer día de la semana epidemiológica o del mes reportado."
resource: "/datos/vigilancia/casos/tos_ferina/datapackage.json#datos/fecha_inicio"
status: stable
tags:
  - snis
  - variable
  - tiempo
  - "TLP:CLEAR"
sources:
  - id: contrato-tos-ferina
    resource: "/datos/vigilancia/casos/tos_ferina/datapackage.json"
    title: "Data Package de Tos ferina"
  - id: catalogo-datos
    resource: "/datos/README.md"
    title: "Catálogo y convenciones de lectura de los datos del SNIS"
generated:
  by: "antigravity/odkn-v0.4"
  at: "2026-12-13T01:25:00Z"
---

# Fecha de inicio del periodo (`fecha_inicio`)

Proporciona un anclaje calendario uniforme que representa el primer día del periodo reportado en cada fila: el domingo inicial de la semana epidemiológica en los formularios semanales (`302`, `302a`) o el día `1` del mes en los formularios mensuales (`301`, `301a`, `301b`, `302b`).[^catalogo-datos]

## Semántica y advertencias de uso

- El tipo físico y el formato de fecha viven exclusivamente en el contrato `datapackage.json` de cada dataset, como [Tos ferina](../datos/vigilancia/casos/tos_ferina/readme.md).[^contrato-tos-ferina]
- En series semanales, `fecha_inicio` para la semana epidemiológica `1` puede caer en los últimos días de diciembre del año calendario anterior a `gestion`, dado que la semana `1` comienza el domingo de la primera semana con al menos cuatro días del año nuevo.[^catalogo-datos]
- Facilita el ordenamiento cronológico y la graficación de series sin ambigüedad cuando se consultan múltiples gestiones o se comparan datasets semanales con mensuales.[^catalogo-datos]

[^contrato-tos-ferina]: Contrato Frictionless Data Package de referencia en [datos/vigilancia/casos/tos_ferina/datapackage.json](../datos/vigilancia/casos/tos_ferina/datapackage.json).
[^catalogo-datos]: Sección «Tiempo» en [datos/README.md](../datos/README.md).
