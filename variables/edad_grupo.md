---
type: Variable
title: "Grupo de edad (`edad_grupo`)"
description: "Definición semántica Contract-First de la etiqueta corta de banda etaria que acompaña a los límites numéricos [edad_desde, edad_hasta) en los datasets del SNIS."
resource: "/datos/vigilancia/casos/tos_ferina/datapackage.json#datos/edad_grupo"
status: stable
tags:
  - snis
  - variable
  - poblacion
  - edad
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
      path: /rules/bandas_edad_longitudinales.md
---

# Grupo de edad (`edad_grupo`)

Resume en una etiqueta legible y corta (por ejemplo, `<6m`, `6-11m`, `1-4`, `60+`) la banda de edad de cada registro, complementando los límites numéricos `edad_desde` y `edad_hasta`.[^catalogo-datos]

## Semántica y relación con `edad_desde` y `edad_hasta`

- El tipo físico de la columna se declara únicamente en el contrato `datapackage.json` de cada dataset, como [Tos ferina](../datos/vigilancia/casos/tos_ferina/readme.md).[^contrato-tos-ferina]
- Toda banda sigue la convención de intervalo semiabierto `[edad_desde, edad_hasta)` en años: así, `1-4` representa edades mayores o iguales a 1 año y estrictamente menores a 5 años (`edad_desde = 1`, `edad_hasta = 5`), y `60+` representa un intervalo sin límite superior (`edad_hasta` nulo).[^catalogo-datos]

## Advertencias longitudinales

- Las bandas etarias cambian a lo largo de las gestiones en los formularios del SNIS; no deben asumirse etiquetas idénticas a través de todo el periodo `2001–2025`.[^catalogo-datos]
- Para comparaciones entre gestiones o formularios, conviene agrupar sobre los límites numéricos `edad_desde` y `edad_hasta` siguiendo [Bandas de edad semiabiertas y comparabilidad longitudinal](../rules/bandas_edad_longitudinales.md).[^catalogo-datos]

[^contrato-tos-ferina]: Contrato Frictionless Data Package de referencia en [datos/vigilancia/casos/tos_ferina/datapackage.json](../datos/vigilancia/casos/tos_ferina/datapackage.json).
[^catalogo-datos]: Sección «Población» en [datos/README.md](../datos/README.md).
