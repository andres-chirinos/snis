---
type: Dataset
title: "Visitas familiares planificadas"
description: "Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2023. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/gestion_comunidad/visitas_familiares_planificadas/datos.parquet"
status: stable
tags:
  - "servicios"
  - "gestion_comunidad"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/gestion_comunidad/visitas_familiares_planificadas/datapackage.json"
    title: "Data Package de Visitas familiares planificadas"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2023.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Visitas familiares planificadas"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2023-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/gestion_comunidad/visitas_familiares_planificadas/datapackage.json
      sha256: cac12b90b5b730d06240d784cf1020f7ee715f8f8e77df1e2c2381e3d8b14682
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/gestion_comunidad/visitas_familiares_planificadas/datapackage.json
      sha256: cac12b90b5b730d06240d784cf1020f7ee715f8f8e77df1e2c2381e3d8b14682
      format: parquet
  distributions:
    - path: /datos/servicios/gestion_comunidad/visitas_familiares_planificadas/datos.parquet
      sha256: d23aff90476c632152a8c68df1f78ed4d53a663317ee179202c7df754150606e
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 75665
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
# Visitas familiares planificadas

Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2023. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2023 |
| Periodicidad | mensual |
| Municipios con registros | 342 |
| Desagregación |  |
| Filas | 29.394 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 463.274 |
| 2016 | 705.560 |
| 2017 | 780.782 |
| 2018 | 832.689 |
| 2019 | 777.205 |
| 2020 | 554.722 |
| 2021 | 584.569 |
| 2022 | 658.234 |
| 2023 | 780.250 |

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
from 'datos/servicios/gestion_comunidad/visitas_familiares_planificadas/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/gestion_comunidad/visitas_familiares_planificadas/datos.parquet'
where gestion = 2023 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015 | 301a | N°de visitas familiares planificadas | 3.0.1 (2016) |
| 2016 | 301a | N°de visitas familiares planificadas | 3.0.2 (2016) |
| 2017 | 301a | N°de visitas familiares planificadas | 4.0.0 (2018) |
| 2018 | 301a | N°de visitas familiares planificadas | 4.0.1 (2018) |
| 2019-2020 | 301a | N°de visitas familiares planificadas | 5.0.1 (2020) |
| 2021 | 301a | N°de visitas familiares planificadas | 6.0.0 (2021) |
| 2022-2023 | 301a | N°de visitas familiares planificadas | 6.0.1 (2022) |

[^datapackage]: Data Package de Visitas familiares planificadas (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2023.aspx).
