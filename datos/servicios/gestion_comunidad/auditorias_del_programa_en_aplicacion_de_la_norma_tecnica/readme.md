---
type: Dataset
title: "Auditorias del programa en aplicación de la norma técnica"
description: "Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2023. Fuente: SNIS, formularios 301b."
resource: "/datos/servicios/gestion_comunidad/auditorias_del_programa_en_aplicacion_de_la_norma_tecnica/datos.parquet"
status: stable
tags:
  - "servicios"
  - "gestion_comunidad"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/gestion_comunidad/auditorias_del_programa_en_aplicacion_de_la_norma_tecnica/datapackage.json"
    title: "Data Package de Auditorias del programa en aplicación de la norma técnica"
  - id: "snis-form-301b"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301b_2023.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301b"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Auditorias del programa en aplicación de la norma técnica"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2023-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/gestion_comunidad/auditorias_del_programa_en_aplicacion_de_la_norma_tecnica/datapackage.json
      sha256: a5869356cee6e224ce75ee1bcc56ac37fc2702c15b6b3020b3b419f8b123a335
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/gestion_comunidad/auditorias_del_programa_en_aplicacion_de_la_norma_tecnica/datapackage.json
      sha256: a5869356cee6e224ce75ee1bcc56ac37fc2702c15b6b3020b3b419f8b123a335
      format: parquet
  distributions:
    - path: /datos/servicios/gestion_comunidad/auditorias_del_programa_en_aplicacion_de_la_norma_tecnica/datos.parquet
      sha256: feabd2a49ab9f04a12cae5f8a5a3857f142566c78b1761ef305e195a4cb682d7
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 3694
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
---
# Auditorias del programa en aplicación de la norma técnica

Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2023. Fuente: SNIS, formularios 301b.[^datapackage][^snis-form-301b]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2023 |
| Periodicidad | mensual |
| Municipios con registros | 31 |
| Desagregación |  |
| Filas | 450 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 361 |
| 2016 | 196 |
| 2017 | 128 |
| 2018 | 115 |
| 2019 | 124 |
| 2020 | 37 |
| 2021 | 357 |
| 2022 | 519 |
| 2023 | 584 |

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
from 'datos/servicios/gestion_comunidad/auditorias_del_programa_en_aplicacion_de_la_norma_tecnica/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/gestion_comunidad/auditorias_del_programa_en_aplicacion_de_la_norma_tecnica/datos.parquet'
where gestion = 2023 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015-2023 | 301b | Nº de auditorias del Programa en aplicación de la norma técnica |  |

[^datapackage]: Data Package de Auditorias del programa en aplicación de la norma técnica (`datapackage.json`).
[^snis-form-301b]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301b (https://estadisticas.minsalud.gob.bo/Reportes/Form_301b_2023.aspx).
