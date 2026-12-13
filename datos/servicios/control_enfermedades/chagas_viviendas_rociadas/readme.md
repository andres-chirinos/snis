---
type: Dataset
title: "Chagas: viviendas rociadas"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2006, 2010-2025. Fuente: SNIS, formularios 301, 301a."
resource: "/datos/servicios/control_enfermedades/chagas_viviendas_rociadas/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/chagas_viviendas_rociadas/datapackage.json"
    title: "Data Package de Chagas: viviendas rociadas"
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
      es: "Chagas: viviendas rociadas"
  coverage:
    temporal:
      start: "2001-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/chagas_viviendas_rociadas/datapackage.json
      sha256: f3896028a0bee4ab8e24e819b89f1e232a1028dd964f510bea12e4cbe05e5f19
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/chagas_viviendas_rociadas/datapackage.json
      sha256: f3896028a0bee4ab8e24e819b89f1e232a1028dd964f510bea12e4cbe05e5f19
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/chagas_viviendas_rociadas/datos.parquet
      sha256: 947632930fb0c3688b47b487a0e6849406bea04521644b8d7b61e93871327e11
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 38478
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
# Chagas: viviendas rociadas

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2006, 2010-2025. Fuente: SNIS, formularios 301, 301a.[^datapackage][^snis-form-301][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2001-2006, 2010-2025 |
| Periodicidad | mensual |
| Municipios con registros | 199 |
| Desagregación |  |
| Filas | 12.231 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2001 | 81.542 |
| 2002 | 15.526 |
| 2003 | 247.101 |
| 2004 | 94.983 |
| 2005 | 180.991 |
| 2006 | 47.617 |
| 2010 | 22.433 |
| 2011 | 36.609 |
| 2012 | 36.287 |
| 2013 | 28.281 |
| 2014 | 34.655 |
| 2015 | 19.939 |
| 2016 | 27.473 |
| 2017 | 22.711 |
| 2018 | 19.910 |
| 2019 | 11.017 |
| 2020 | 7.042 |
| 2021 | 16.279 |
| 2022 | 16.212 |
| 2023 | 12.576 |
| 2024 | 13.800 |
| 2025 | 8.267 |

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
from 'datos/servicios/control_enfermedades/chagas_viviendas_rociadas/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/chagas_viviendas_rociadas/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2001-2006 | 301 | Viviendas rociadas |  |
| 2010-2011 | 301 | Viviendas Roceadas |  |
| 2012 | 301 | l 25.8 Viviendas Roceadas |  |
| 2013 | 301 | Viviendas Roceadas |  |
| 2014 | 301 | 25.8 Viviendas Roceadas | 2.0.0 (2014) |
| 2015 | 301a | Total Viviendas Roceadas | 3.0.1 (2016) |
| 2016-2023 | 301a | Viviendas Roceadas |  |
| 2024-2025 | 301a | 8. Viviendas Rociadas |  |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- Algunas variables no tienen columnas de detalle con valores, sólo el total: se publica el total, sin desagregación.

[^datapackage]: Data Package de Chagas: viviendas rociadas (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
