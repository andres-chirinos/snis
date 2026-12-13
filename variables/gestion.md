---
type: Variable
title: "Gestión (`gestion`)"
description: "Definición semántica Contract-First del año calendario (gestión) del registro en los datasets del SNIS."
resource: "/datos/vigilancia/casos/tos_ferina/datapackage.json#datos/gestion"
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

# Gestión (`gestion`)

Representa el año calendario (gestión) al que corresponde el reporte semanal o mensual notificado en los tableros del SNIS.[^catalogo-datos]

## Semántica y alcance

- El tipo físico y la definición tabular se mantienen exclusivamente en los contratos `datapackage.json` de cada dataset, como el de [Tos ferina](../datos/vigilancia/casos/tos_ferina/readme.md).[^contrato-tos-ferina]
- En el repositorio, la cobertura histórica abarca de `2001` a `2025`, aunque cada dataset incluye únicamente las gestiones en que la variable existió y registró eventos positivos en el formulario correspondiente.[^catalogo-datos]

## Advertencias longitudinales

- Los cambios de diseño de formularios (especialmente en `2015`, cuando `301` se divide en `301a`/`301b` y `302` en `302a`/`302b`, y en `2024`) pueden implicar cambios de categorías, definiciones o bandas de edad entre gestiones.[^catalogo-datos]
- El tablero `302b` no existe para la gestión `2019`, por lo que los datasets provenientes del formulario `302b` presentan un salto esperado entre `2018` y `2020`.[^catalogo-datos]

[^contrato-tos-ferina]: Contrato Frictionless Data Package de referencia en [datos/vigilancia/casos/tos_ferina/datapackage.json](../datos/vigilancia/casos/tos_ferina/datapackage.json).
[^catalogo-datos]: Sección «Tiempo» en [datos/README.md](../datos/README.md).
