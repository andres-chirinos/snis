---
type: Dataset
title: "Electrocardiogramas realizados"
description: "Estudios y procedimientos realizados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301b."
resource: "/datos/servicios/diagnostico_tratamiento/electrocardiogramas_realizados/datos.parquet"
status: stable
tags:
  - "servicios"
  - "diagnostico_tratamiento"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/diagnostico_tratamiento/electrocardiogramas_realizados/datapackage.json"
    title: "Data Package de Electrocardiogramas realizados"
  - id: "snis-form-301b"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301b_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301b"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Electrocardiogramas realizados"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/diagnostico_tratamiento/electrocardiogramas_realizados/datapackage.json
      sha256: 289ccb2b54639670003b729093c857f73c6dc8014c673a33f5c169e798292928
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/diagnostico_tratamiento/electrocardiogramas_realizados/datapackage.json
      sha256: 289ccb2b54639670003b729093c857f73c6dc8014c673a33f5c169e798292928
      format: parquet
  distributions:
    - path: /datos/servicios/diagnostico_tratamiento/electrocardiogramas_realizados/datos.parquet
      sha256: 067175cc722a55b201391155660aa71e58ee940d7230fcc009bd82db465bc4f5
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 44335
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
# Electrocardiogramas realizados

Estudios y procedimientos realizados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301b.[^datapackage][^snis-form-301b]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | mensual |
| Municipios con registros | 81 |
| Desagregación | sexo, servicio |
| Filas | 15.351 |

Valores de `servicio` (servicio):

- consulta externa (2024-2025)
- emergencia (2024-2025)
- internación (2024-2025)
- quirófano (2024-2025)

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 112.844 |
| 2016 | 143.648 |
| 2017 | 166.324 |
| 2018 | 198.972 |
| 2019 | 274.088 |
| 2020 | 117.201 |
| 2021 | 170.463 |
| 2022 | 257.690 |
| 2023 | 354.293 |
| 2024 | 335.532 |
| 2025 | 392.314 |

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
| `servicio` | string | Servicio que atiende o pide el estudio. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/diagnostico_tratamiento/electrocardiogramas_realizados/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/diagnostico_tratamiento/electrocardiogramas_realizados/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/diagnostico_tratamiento/electrocardiogramas_realizados/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015-2025 | 301b | N° de electrocardiogramas realizados |  |

[^datapackage]: Data Package de Electrocardiogramas realizados (`datapackage.json`).
[^snis-form-301b]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301b (https://estadisticas.minsalud.gob.bo/Reportes/Form_301b_2025.aspx).
