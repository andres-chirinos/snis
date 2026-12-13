---
type: Dataset
title: "Pacientes referidos recibidos por el establecimiento"
description: "Pacientes o referencias registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/referencias/pacientes_referidos_recibidos_por_el_establecimiento/datos.parquet"
status: stable
tags:
  - "servicios"
  - "referencias"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/referencias/pacientes_referidos_recibidos_por_el_establecimiento/datapackage.json"
    title: "Data Package de Pacientes referidos recibidos por el establecimiento"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Pacientes referidos recibidos por el establecimiento"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/referencias/pacientes_referidos_recibidos_por_el_establecimiento/datapackage.json
      sha256: 56c14e87a093e8ea41e4ed26ea2c7b9393f80ab167f57b7e9894d865cba6c8a5
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/referencias/pacientes_referidos_recibidos_por_el_establecimiento/datapackage.json
      sha256: 56c14e87a093e8ea41e4ed26ea2c7b9393f80ab167f57b7e9894d865cba6c8a5
      format: parquet
  distributions:
    - path: /datos/servicios/referencias/pacientes_referidos_recibidos_por_el_establecimiento/datos.parquet
      sha256: 666eb8e7e6e46811e78e33e792de85c873a4554bbdd4dc19f207bc981bdf3d38
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 72454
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
# Pacientes referidos recibidos por el establecimiento

Pacientes o referencias registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | mensual |
| Municipios con registros | 341 |
| Desagregación |  |
| Filas | 22.800 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 176.845 |
| 2016 | 212.014 |
| 2017 | 274.440 |
| 2018 | 345.050 |
| 2019 | 440.731 |
| 2020 | 311.202 |
| 2021 | 447.574 |
| 2022 | 636.560 |
| 2023 | 837.762 |
| 2024 | 867.996 |
| 2025 | 856.427 |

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
from 'datos/servicios/referencias/pacientes_referidos_recibidos_por_el_establecimiento/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/referencias/pacientes_referidos_recibidos_por_el_establecimiento/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015 | 301a | Pacientes referidos recibidos por el establecimiento | 3.0.1 (2016) |
| 2016 | 301a | Pacientes referidos recibidos por el establecimiento | 3.0.2 (2016) |
| 2017 | 301a | Pacientes referidos recibidos por el establecimiento | 4.0.0 (2018) |
| 2018 | 301a | Pacientes referidos recibidos por el establecimiento | 4.0.1 (2018) |
| 2019-2020 | 301a | Pacientes referidos recibidos por el establecimiento | 5.0.1 (2020) |
| 2021 | 301a | Pacientes referidos recibidos por el establecimiento | 6.0.0 (2021) |
| 2022-2023 | 301a | Pacientes referidos recibidos por el establecimiento | 6.0.1 (2022) |
| 2024-2025 | 301a | Pacientes referidos recibidos por el establecimiento | 7.0.1 (2026) |

[^datapackage]: Data Package de Pacientes referidos recibidos por el establecimiento (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
