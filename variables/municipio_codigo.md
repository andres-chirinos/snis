---
type: Variable
title: "Código de municipio (`municipio_codigo`)"
description: "Definición semántica Contract-First del código municipal de 6 dígitos del SNIS enlazada a la clasificación de referencia de municipios."
resource: "/referencias/municipios/datapackage.json#datos/municipio_codigo"
status: stable
tags:
  - snis
  - variable
  - territorio
  - municipios
  - "TLP:CLEAR"
sources:
  - id: contrato-municipios
    resource: "/referencias/municipios/datapackage.json"
    title: "Data Package de Municipios del SNIS"
  - id: clasificador-municipios
    resource: "/referencias/municipios/readme.md"
    title: "Municipios (clasificación controlada SNIS)"
  - id: catalogo-datos
    resource: "/datos/README.md"
    title: "Catálogo y convenciones de lectura de los datos del SNIS"
generated:
  by: "antigravity/odkn-v0.4"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  relations:
    - predicate: dct:conformsTo
      path: /referencias/municipios/readme.md
    - predicate: skos:exactMatch
      path: /referencias/municipios/readme.md
---

# Código de municipio (`municipio_codigo`)

Identifica de forma unívoca cada uno de los 344 municipios del Sistema Nacional de Información en Salud (SNIS) en todos los datasets publicados en [`datos/`](../datos/README.md).[^catalogo-datos]

## Semántica y estructura

- El código concatena tres niveles territoriales en seis dígitos (`DDPPMM`): departamento (2 dígitos), provincia (2 dígitos) y municipio (2 dígitos).[^catalogo-datos]
- La definición física del campo reside en el contrato [`datapackage.json`](../referencias/municipios/datapackage.json), y la tabla controlada de códigos, nombres vigentes, provincias y departamentos se gobierna desde [Municipios](../referencias/municipios/readme.md).[^contrato-municipios][^clasificador-municipios]

## Advertencias de uso

- En los archivos crudos de [`descarga/`](../descarga/README.md), el código municipal se almacena sin el cero inicial (5 caracteres en los departamentos cuyo código empieza por `0`). En los datasets publicados en `datos/` y en `referencias/municipios/`, el código ya se encuentra normalizado a 6 dígitos como texto.[^catalogo-datos]
- Cuando un municipio cambia de denominación entre gestiones, las columnas `municipio` y `departamento` conservan el nombre más reciente asociado al mismo `municipio_codigo`.[^clasificador-municipios]
- Para completar combinaciones sin notificación (ceros implícitos) o agregar por provincia, debe utilizarse `municipio_codigo` como llave de cruce contra [`referencias/municipios/datos.parquet`](../referencias/municipios/readme.md).[^catalogo-datos]

[^contrato-municipios]: Contrato Frictionless Data Package en [referencias/municipios/datapackage.json](../referencias/municipios/datapackage.json).
[^clasificador-municipios]: Clasificación controlada de los 344 municipios en [referencias/municipios/readme.md](../referencias/municipios/readme.md).
[^catalogo-datos]: Sección «Territorio» en [datos/README.md](../datos/README.md).
