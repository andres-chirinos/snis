---
type: Dataset
title: "Segundas visitas familiares realizadas"
description: "Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/gestion_comunidad/segundas_visitas_familiares_realizadas/datos.parquet"
status: stable
tags:
  - "servicios"
  - "gestion_comunidad"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/gestion_comunidad/segundas_visitas_familiares_realizadas/datapackage.json"
    title: "Data Package de Segundas visitas familiares realizadas"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Segundas visitas familiares realizadas"
  coverage:
    temporal:
      start: "2024-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/gestion_comunidad/segundas_visitas_familiares_realizadas/datapackage.json
      sha256: 47d6220900abf72b5d27709b2d1043ae06a836b1cedf99f6bcbb0fba2fd31ac0
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/gestion_comunidad/segundas_visitas_familiares_realizadas/datapackage.json
      sha256: 47d6220900abf72b5d27709b2d1043ae06a836b1cedf99f6bcbb0fba2fd31ac0
      format: parquet
  distributions:
    - path: /datos/servicios/gestion_comunidad/segundas_visitas_familiares_realizadas/datos.parquet
      sha256: fcd7dd62ee37f7eb72dc473ee0e65dc41c99225ce17de16ae0ad0252aad87c4f
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 25103
  lineage:
    - relation: prov:wasDerivedFrom
      path: /descarga/README.md
      title: "Descarga de tableros del SNIS"
    - relation: prov:wasGeneratedBy
      path: /construccion/README.md
      engine: duckdb
      job: construccion/p04_datasets.py
    - relation: prov:used
      path: /contexto/sistemas/soaps/README.md
      title: "Reglas de SOAPS"
  relations:
    - predicate: dct:spatial
      ref: wd:Q750
    - predicate: dcat:theme
      ref: wd:Q12147
    - predicate: skos:related
      path: /referencias/municipios/readme.md
    - predicate: skos:related
      path: /datos/servicios/gestion_comunidad/visitas_familiares_realizadas/readme.md
    - predicate: skos:related
      path: /datos/servicios/gestion_comunidad/primeras_visitas_familares_realizadas/readme.md
    - predicate: skos:related
      path: /datos/servicios/gestion_comunidad/terceras_visitas_familiares/readme.md
---
# Segundas visitas familiares realizadas

Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2024-2025 |
| Periodicidad | mensual |
| Municipios con registros | 335 |
| Desagregación |  |
| Filas | 6.049 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2024 | 256.975 |
| 2025 | 386.236 |

## Cómo utilizar

Cada fila da el número de cantidad de un periodo, un municipio y una población. Para obtener un total, sume las filas: el dataset no tiene filas de total. Una combinación sin fila significa que no hubo registros. Las convenciones de tiempo, territorio y población están en el [catálogo](../../../README.md#cómo-leer-los-datos).

| Columna | Tipo | Descripción |
| --- | --- | --- |
| `gestion` | integer | Año calendario (gestión) del registro. |
| `mes` | integer | Mes, de 1 a 12. |
| `fecha_inicio` | date | Primer día de la semana o del mes. |
| `departamento` | string | Nombre del departamento. |
| `municipio` | string | Nombre del municipio. |
| `municipio_codigo` | string | Código del municipio, 6 dígitos: departamento (2), provincia (2) y municipio (2). |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/gestion_comunidad/segundas_visitas_familiares_realizadas/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/gestion_comunidad/segundas_visitas_familiares_realizadas/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Visitas familiares realizadas](../../../servicios/gestion_comunidad/visitas_familiares_realizadas/readme.md): 2015-2023, formulario 301a.
- [Primeras visitas familares realizadas](../../../servicios/gestion_comunidad/primeras_visitas_familares_realizadas/readme.md): 2024-2025, formulario 301a.
- Segundas visitas familiares realizadas (este dataset): 2024-2025, formulario 301a.
- [Terceras visitas familiares](../../../servicios/gestion_comunidad/terceras_visitas_familiares/readme.md): 2024-2025, formulario 301a.

Hasta 2023 el formulario cuenta las visitas familiares realizadas; desde 2024, la primera, la segunda y la tercera visita. Consultarlos juntos como una serie supone que las tres suman lo mismo que "visitas realizadas"; el formulario no lo dice.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/gestion_comunidad/visitas_familiares_realizadas/datos.parquet',
    'datos/servicios/gestion_comunidad/primeras_visitas_familares_realizadas/datos.parquet',
    'datos/servicios/gestion_comunidad/segundas_visitas_familiares_realizadas/datos.parquet',
    'datos/servicios/gestion_comunidad/terceras_visitas_familiares/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2024-2025 | 301a | 9.24 Nro de segundas visitas Familiares realizadas | 7.0.1 (2026) |

[^datapackage]: Data Package de Segundas visitas familiares realizadas (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
