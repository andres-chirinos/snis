---
type: Classification
title: "Municipios"
description: "Código y nombre de los 344 municipios del SNIS."
resource: "/referencias/municipios/datos.parquet"
status: stable
tags:
  - "referencias"
  - "municipios"
  - "bolivia"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/referencias/municipios/datapackage.json"
    title: "Data Package de Municipios del SNIS"
  - id: "establecimientos"
    resource: "/descarga/dimensiones/establecimientos/README.md"
    title: "Padrón de establecimientos de salud (SNIS)"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Municipios"
  metadata:
    - standard: datapackage/2.0
      path: /referencias/municipios/datapackage.json
      sha256: 66b8546f5d0abea8104d194e7c32814b73a40c24d06a0c91f6b5263497245294
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /referencias/municipios/datapackage.json
      sha256: 66b8546f5d0abea8104d194e7c32814b73a40c24d06a0c91f6b5263497245294
      format: parquet
  distributions:
    - path: /referencias/municipios/datos.parquet
      sha256: 4630f060611e963b7924c9e9097253557a6ba341040a007ae781a01aa2a03879
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 4256
  lineage:
    - relation: prov:wasDerivedFrom
      path: /descarga/dimensiones/establecimientos/README.md
      title: "Padrón de establecimientos de salud (SNIS)"
    - relation: prov:wasGeneratedBy
      path: /construccion/README.md
      engine: duckdb
      job: construccion/p05_documentacion.py
  relations:
    - predicate: dct:spatial
      ref: wd:Q750
    - predicate: skos:exactMatch
      ref: wd:Q151885
---
# Municipios

Código y nombre de los 344 municipios de los 9 departamentos, según el padrón de establecimientos de salud del SNIS. Sirve para unir los datasets con otras fuentes por municipio o para completar municipios sin registros.[^datapackage][^establecimientos]

## Cómo utilizar

| Columna | Descripción |
| --- | --- |
| `municipio_codigo` | Código del municipio, 6 dígitos: departamento (2), provincia (2) y municipio (2). |
| `municipio` | Nombre más reciente del municipio. |
| `provincia_codigo` | Código de la provincia, 4 dígitos. |
| `departamento_codigo` | Código del departamento, 2 dígitos. |
| `departamento` | Nombre del departamento. |

```sql
-- Casos de tos ferina de 2024 por provincia
select m.provincia_codigo, sum(c.casos) as casos
from 'datos/vigilancia/casos/tos_ferina/datos.parquet' c
join 'referencias/municipios/datos.parquet' m using (municipio_codigo)
where c.gestion = 2024 group by all order by casos desc;
```

## De dónde viene

Del padrón de establecimientos que acompaña a los tableros del SNIS ([`descarga/dimensiones/establecimientos`](../../descarga/dimensiones/establecimientos/)). Cuando un municipio cambia de nombre entre gestiones, se usa el más reciente.

[^datapackage]: Data Package de Municipios del SNIS (`datapackage.json`).
[^establecimientos]: Padrón de establecimientos de salud (SNIS) (`descarga/dimensiones/establecimientos/README.md`).
