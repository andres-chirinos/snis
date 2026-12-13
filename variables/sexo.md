---
type: Variable
title: "Sexo (`sexo`)"
description: "Definición semántica Contract-First del sexo de la persona (o animal en rabia canina) reportado en los datasets del SNIS."
resource: "/datos/vigilancia/casos/tos_ferina/datapackage.json#datos/sexo"
status: stable
tags:
  - snis
  - variable
  - poblacion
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
      path: /rules/correcciones_rotulos.md
    - predicate: skos:related
      path: /rules/registros_implausibles.md
---

# Sexo (`sexo`)

Indica el sexo registrado en el tablero del SNIS mediante dos valores estandarizados: `mujer` y `hombre`.[^catalogo-datos]

## Semántica y presencia en los datasets

- El tipo físico reside en los contratos `datapackage.json` de cada dataset que incluye esta dimensión, como [Tos ferina](../datos/vigilancia/casos/tos_ferina/readme.md).[^contrato-tos-ferina]
- Cada dataset conserva la columna `sexo` únicamente cuando el formulario de origen desagrega la variable por sexo; en gestiones antiguas donde el tablero no distingue sexo, el valor es nulo o la columna se omite si nunca está poblada.[^catalogo-datos]

## Advertencias de calidad y correcciones

- **Plantillas mal rotuladas:** en varios grupos del SNIS (por ejemplo, vacunas `301a` 2015–2023 o grupos del `302b`), el tablero original rotula las columnas de sexo con etiquetas de lugar o de caso; el pipeline corrige estos encabezados con evidencia documentada en [Correcciones basadas en evidencia para rótulos de plantillas SNIS](../rules/correcciones_rotulos.md).[^catalogo-datos]
- **Totales sin sexo en `302` (2001–2007):** en variables donde `-M` siempre vale `0` y `TOTAL-H` iguala a `TOTAL`, las columnas representan ambos sexos agregados y se publican sin desagregación por `sexo`.[^catalogo-datos]
- **Registros implausibles:** pueden existir conteos en un sexo excluido por la definición clínica (por ejemplo, cáncer de próstata en mujeres o trastornos del puerperio en hombres), que se conservan fielmente y se reportan en advertencias según [Publicación transparente de registros implausibles](../rules/registros_implausibles.md).[^catalogo-datos]

[^contrato-tos-ferina]: Contrato Frictionless Data Package de referencia en [datos/vigilancia/casos/tos_ferina/datapackage.json](../datos/vigilancia/casos/tos_ferina/datapackage.json).
[^catalogo-datos]: Secciones «Población», «Registros implausibles» y «Correcciones de rótulos» en [datos/README.md](../datos/README.md).
