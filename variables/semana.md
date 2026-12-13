---
type: Variable
title: "Semana epidemiológica (`semana`)"
description: "Definición semántica Contract-First de la semana epidemiológica de notificación (1 a 53, de domingo a sábado) en vigilancia epidemiológica del SNIS."
resource: "/datos/vigilancia/casos/tos_ferina/datapackage.json#datos/semana"
status: stable
tags:
  - snis
  - variable
  - tiempo
  - vigilancia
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
x-odkn:
  relations:
    - predicate: skos:related
      path: /rules/formularios_301_302.md
---

# Semana epidemiológica (`semana`)

Identifica la semana epidemiológica de notificación en los datasets provenientes de los formularios semanales de vigilancia epidemiológica (`302` y `302a`).[^catalogo-datos]

## Semántica y convención calendario

- El tipo físico y las propiedades del campo residen en los contratos `datapackage.json` de cada dataset semanal, como [Tos ferina](../datos/vigilancia/casos/tos_ferina/readme.md).[^contrato-tos-ferina]
- Cada semana epidemiológica transcurre de domingo a sábado, y la semana `1` corresponde a la primera semana que contiene al menos cuatro días del año calendario nuevo.[^catalogo-datos]
- Por esta convención, algunas gestiones tienen 53 semanas epidemiológicas (`2003`, `2008`, `2014`, `2020` y `2025`), mientras que el resto tiene 52.[^catalogo-datos]

## Relación con formularios mixtos

- Cuando un dataset combina series provenientes de formularios semanales y mensuales (ver [Separación de formularios 301/301a/301b y 302/302a/302b](../rules/formularios_301_302.md)), contiene simultáneamente las columnas `semana` y `mes`, pero cada fila puebla solo una de ellas según su formulario de origen.[^catalogo-datos]

[^contrato-tos-ferina]: Contrato Frictionless Data Package de referencia en [datos/vigilancia/casos/tos_ferina/datapackage.json](../datos/vigilancia/casos/tos_ferina/datapackage.json).
[^catalogo-datos]: Sección «Tiempo» en [datos/README.md](../datos/README.md).
