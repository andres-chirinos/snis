---
type: Dataset
title: "Actividades educativas en salud"
description: "Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2010-2025. Fuente: SNIS, formularios 301, 301a."
resource: "/datos/servicios/gestion_comunidad/actividades_educativas_en_salud/datos.parquet"
status: stable
tags:
  - "servicios"
  - "gestion_comunidad"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/gestion_comunidad/actividades_educativas_en_salud/datapackage.json"
    title: "Data Package de Actividades educativas en salud"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Actividades educativas en salud"
  coverage:
    temporal:
      start: "2010-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/gestion_comunidad/actividades_educativas_en_salud/datapackage.json
      sha256: 8d263609d86897ee5754d13cc79d50591eb4dc5c2a570d05bc85fe0da7994f56
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/gestion_comunidad/actividades_educativas_en_salud/datapackage.json
      sha256: 8d263609d86897ee5754d13cc79d50591eb4dc5c2a570d05bc85fe0da7994f56
      format: parquet
  distributions:
    - path: /datos/servicios/gestion_comunidad/actividades_educativas_en_salud/datos.parquet
      sha256: 015272fa7fa42b9bc1afb0860122de26ea045e07f7822a45dab3cc52fe1abcbd
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 110277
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
---
# Actividades educativas en salud

Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2010-2025. Fuente: SNIS, formularios 301, 301a.[^datapackage][^snis-form-301][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2010-2025 |
| Periodicidad | mensual |
| Municipios con registros | 344 |
| Desagregación |  |
| Filas | 53.518 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2010 | 120.617 |
| 2011 | 117.883 |
| 2012 | 104.109 |
| 2013 | 120.474 |
| 2014 | 108.694 |
| 2015 | 99.958 |
| 2016 | 110.268 |
| 2017 | 112.768 |
| 2018 | 129.462 |
| 2019 | 124.513 |
| 2020 | 122.216 |
| 2021 | 147.925 |
| 2022 | 176.639 |
| 2023 | 269.966 |
| 2024 | 280.572 |
| 2025 | 267.088 |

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
from 'datos/servicios/gestion_comunidad/actividades_educativas_en_salud/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/gestion_comunidad/actividades_educativas_en_salud/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2010-2013 | 301 | Nº. De actividades educativas en Salud | 1.0.4 (2013) |
| 2014 | 301 | 10.9. Nº. De actividades educativas en Salud | 2.0.0 (2014) |
| 2015 | 301a | Nº de actividades educativas en Salud | 3.0.1 (2016) |
| 2016 | 301a | Nº de actividades educativas en Salud | 3.0.2 (2016) |
| 2017 | 301a | Nº de actividades educativas en Salud | 4.0.0 (2018) |
| 2018 | 301a | Nº de actividades educativas en Salud | 4.0.1 (2018) |
| 2019-2020 | 301a | Nº de actividades educativas en Salud | 5.0.1 (2020) |
| 2021 | 301a | Nº de actividades educativas en Salud | 6.0.0 (2021) |
| 2022-2023 | 301a | Nº de actividades educativas en Salud | 6.0.1 (2022) |
| 2024-2025 | 301a | Nº de actividades educativas en Salud | 7.0.1 (2026) |

[^datapackage]: Data Package de Actividades educativas en salud (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
