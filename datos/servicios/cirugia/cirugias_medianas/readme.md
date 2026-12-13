---
type: Dataset
title: "Cirugias medianas"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301b."
resource: "/datos/servicios/cirugia/cirugias_medianas/datos.parquet"
status: stable
tags:
  - "servicios"
  - "cirugia"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/cirugia/cirugias_medianas/datapackage.json"
    title: "Data Package de Cirugias medianas"
  - id: "snis-form-301b"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301b_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301b"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Cirugias medianas"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/cirugia/cirugias_medianas/datapackage.json
      sha256: 45e07cf84411a16e5619fa8b2e584693c04b3abe13c92466c77afe38bed109b9
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/cirugia/cirugias_medianas/datapackage.json
      sha256: 45e07cf84411a16e5619fa8b2e584693c04b3abe13c92466c77afe38bed109b9
      format: parquet
  distributions:
    - path: /datos/servicios/cirugia/cirugias_medianas/datos.parquet
      sha256: de2c03ecbc4f4d28da8934b49684b964f079fbe7ab40b2934f91f34ada838b1c
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 34968
  lineage:
    - relation: prov:wasDerivedFrom
      path: /descarga/README.md
      title: "Descarga de tableros del SNIS"
    - relation: prov:wasGeneratedBy
      path: /construccion/README.md
      engine: duckdb
      job: construccion/p04_datasets.py
  relations:
    - predicate: dct:spatial
      ref: wd:Q750
    - predicate: dcat:theme
      ref: wd:Q12147
    - predicate: skos:related
      path: /referencias/municipios/readme.md
    - predicate: skos:related
      path: /datos/servicios/cirugia/cirugias_medianas_y_mayores/readme.md
    - predicate: skos:related
      path: /datos/servicios/cirugia/cirugias_mayores/readme.md
---
# Cirugias medianas

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301b.[^datapackage][^snis-form-301b]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | mensual |
| Municipios con registros | 120 |
| Desagregación | sexo |
| Filas | 12.435 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 74.530 |
| 2016 | 79.435 |
| 2017 | 84.460 |
| 2018 | 84.924 |
| 2019 | 84.750 |
| 2020 | 58.119 |
| 2021 | 76.375 |
| 2022 | 90.400 |
| 2023 | 100.243 |
| 2024 | 109.908 |
| 2025 | 113.780 |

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
| `sexo` | string | mujer u hombre. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/cirugia/cirugias_medianas/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/cirugia/cirugias_medianas/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/cirugia/cirugias_medianas/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Cirugías medianas y mayores](../../../servicios/cirugia/cirugias_medianas_y_mayores/readme.md): 2001-2014, formulario 301.
- [Cirugias mayores](../../../servicios/cirugia/cirugias_mayores/readme.md): 2015-2025, formulario 301b.
- Cirugias medianas (este dataset): 2015-2025, formulario 301b.

Hasta 2014 el formulario 301 cuenta juntas las cirugías medianas y mayores; desde 2015 el 301b las cuenta por separado. Consultarlos juntos como una serie supone que las dos suman lo mismo que el total anterior.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/cirugia/cirugias_medianas_y_mayores/datos.parquet',
    'datos/servicios/cirugia/cirugias_mayores/datos.parquet',
    'datos/servicios/cirugia/cirugias_medianas/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015-2025 | 301b | N° de Cirugias medianas |  |

[^datapackage]: Data Package de Cirugias medianas (`datapackage.json`).
[^snis-form-301b]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301b (https://estadisticas.minsalud.gob.bo/Reportes/Form_301b_2025.aspx).
