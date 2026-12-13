---
type: Dataset
title: "Quejas y reclamos realizadas por los usuarios"
description: "Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/gestion_comunidad/quejas_y_reclamos_realizadas_por_los_usuarios/datos.parquet"
status: stable
tags:
  - "servicios"
  - "gestion_comunidad"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/gestion_comunidad/quejas_y_reclamos_realizadas_por_los_usuarios/datapackage.json"
    title: "Data Package de Quejas y reclamos realizadas por los usuarios"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Quejas y reclamos realizadas por los usuarios"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/gestion_comunidad/quejas_y_reclamos_realizadas_por_los_usuarios/datapackage.json
      sha256: d5b300d328d3e036bec14fe912911d818166e8424c6f4c52113771d9495c2648
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/gestion_comunidad/quejas_y_reclamos_realizadas_por_los_usuarios/datapackage.json
      sha256: d5b300d328d3e036bec14fe912911d818166e8424c6f4c52113771d9495c2648
      format: parquet
  distributions:
    - path: /datos/servicios/gestion_comunidad/quejas_y_reclamos_realizadas_por_los_usuarios/datos.parquet
      sha256: 5248520bcae82e9368d2a9f389fa360e5d1094a75fb82e64f8188274ff8c52c1
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 22201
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
# Quejas y reclamos realizadas por los usuarios

Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | mensual |
| Municipios con registros | 293 |
| Desagregación |  |
| Filas | 5.334 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 2.071 |
| 2016 | 1.663 |
| 2017 | 1.767 |
| 2018 | 1.580 |
| 2019 | 1.917 |
| 2020 | 922 |
| 2021 | 2.277 |
| 2022 | 3.362 |
| 2023 | 4.891 |
| 2024 | 6.020 |
| 2025 | 7.165 |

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
from 'datos/servicios/gestion_comunidad/quejas_y_reclamos_realizadas_por_los_usuarios/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/gestion_comunidad/quejas_y_reclamos_realizadas_por_los_usuarios/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015 | 301a | Nº de quejas y reclamos realizadas por los usuarios | 3.0.1 (2016) |
| 2016 | 301a | Nº de quejas y reclamos realizadas por los usuarios | 3.0.2 (2016) |
| 2017 | 301a | Nº de quejas y reclamos realizadas por los usuarios | 4.0.0 (2018) |
| 2018 | 301a | Nº de quejas y reclamos realizadas por los usuarios | 4.0.1 (2018) |
| 2019-2020 | 301a | Nº de quejas y reclamos realizadas por los usuarios | 5.0.1 (2020) |
| 2021 | 301a | Nº de quejas y reclamos realizadas por los usuarios | 6.0.0 (2021) |
| 2022-2023 | 301a | Nº de quejas y reclamos realizadas por los usuarios | 6.0.1 (2022) |
| 2024-2025 | 301a | Nº de quejas y reclamos realizadas por los usuarios | 7.0.1 (2026) |

[^datapackage]: Data Package de Quejas y reclamos realizadas por los usuarios (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
