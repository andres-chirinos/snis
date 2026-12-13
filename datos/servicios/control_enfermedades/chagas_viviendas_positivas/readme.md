---
type: Dataset
title: "Chagas: viviendas positivas"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2007-2025. Fuente: SNIS, formularios 301, 301a."
resource: "/datos/servicios/control_enfermedades/chagas_viviendas_positivas/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/chagas_viviendas_positivas/datapackage.json"
    title: "Data Package de Chagas: viviendas positivas"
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
      es: "Chagas: viviendas positivas"
  coverage:
    temporal:
      start: "2007-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/chagas_viviendas_positivas/datapackage.json
      sha256: 23a33489de4755cf85b01ad407484c54b9e43f0f98ed1479444b697fb21f86e0
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/chagas_viviendas_positivas/datapackage.json
      sha256: 23a33489de4755cf85b01ad407484c54b9e43f0f98ed1479444b697fb21f86e0
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/chagas_viviendas_positivas/datos.parquet
      sha256: c558405cf7ebc963de524d767c06636baf4f65f0863f5c4f5426a8ed4f872236
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 26796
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
# Chagas: viviendas positivas

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2007-2025. Fuente: SNIS, formularios 301, 301a.[^datapackage][^snis-form-301][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2007-2025 |
| Periodicidad | mensual |
| Municipios con registros | 170 |
| Desagregación |  |
| Filas | 10.289 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2007 | 5.079 |
| 2008 | 8.203 |
| 2009 | 7.067 |
| 2010 | 9.868 |
| 2011 | 7.464 |
| 2012 | 5.770 |
| 2013 | 7.397 |
| 2014 | 7.561 |
| 2015 | 4.894 |
| 2016 | 8.481 |
| 2017 | 5.524 |
| 2018 | 4.284 |
| 2019 | 3.345 |
| 2020 | 1.538 |
| 2021 | 5.198 |
| 2022 | 4.665 |
| 2023 | 4.629 |
| 2024 | 3.601 |
| 2025 | 3.068 |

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
from 'datos/servicios/control_enfermedades/chagas_viviendas_positivas/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/chagas_viviendas_positivas/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2007-2009 | 301 | Viviendas positivas |  |
| 2010-2011 | 301 | Viviendas Positivas |  |
| 2012 | 301 | l 25.7 Viviendas Positivas |  |
| 2013 | 301 | Viviendas Positivas |  |
| 2014 | 301 | 25.7 Viviendas Positivas | 2.0.0 (2014) |
| 2015 | 301a | Total Viviendas Positivas | 3.0.1 (2016) |
| 2016-2023 | 301a | Viviendas Positivas |  |
| 2024-2025 | 301a | 7. Viviendas Positivas |  |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- Algunas variables no tienen columnas de detalle con valores, sólo el total: se publica el total, sin desagregación.

[^datapackage]: Data Package de Chagas: viviendas positivas (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
