---
type: Dataset
title: "Pacientes referidos del establecimiento a la medicina tradicional"
description: "Pacientes o referencias registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/referencias/pacientes_referidos_del_establecimiento_a_la_medicina_tradic/datos.parquet"
status: stable
tags:
  - "servicios"
  - "referencias"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/referencias/pacientes_referidos_del_establecimiento_a_la_medicina_tradic/datapackage.json"
    title: "Data Package de Pacientes referidos del establecimiento a la medicina tradicional"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Pacientes referidos del establecimiento a la medicina tradicional"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/referencias/pacientes_referidos_del_establecimiento_a_la_medicina_tradic/datapackage.json
      sha256: 2815d9ddc74c06c9e00d412fbed36cf87cb609f4a801c10e460afed8ce816437
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/referencias/pacientes_referidos_del_establecimiento_a_la_medicina_tradic/datapackage.json
      sha256: 2815d9ddc74c06c9e00d412fbed36cf87cb609f4a801c10e460afed8ce816437
      format: parquet
  distributions:
    - path: /datos/servicios/referencias/pacientes_referidos_del_establecimiento_a_la_medicina_tradic/datos.parquet
      sha256: 52f942668aa31cc7438aac33d865058e3f8439eb37a9b0d82685eca517fa66c9
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 9352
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
# Pacientes referidos del establecimiento a la medicina tradicional

Pacientes o referencias registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | mensual |
| Municipios con registros | 163 |
| Desagregación |  |
| Filas | 1.631 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 844 |
| 2016 | 1.616 |
| 2017 | 1.361 |
| 2018 | 1.095 |
| 2019 | 1.723 |
| 2020 | 276 |
| 2021 | 249 |
| 2022 | 391 |
| 2023 | 423 |
| 2024 | 837 |
| 2025 | 594 |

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
from 'datos/servicios/referencias/pacientes_referidos_del_establecimiento_a_la_medicina_tradic/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/referencias/pacientes_referidos_del_establecimiento_a_la_medicina_tradic/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015 | 301a | Pacientes referidos del establecimiento a la medicina tradicional | 3.0.1 (2016) |
| 2016 | 301a | Pacientes referidos del establecimiento a la medicina tradicional | 3.0.2 (2016) |
| 2017 | 301a | Pacientes referidos del establecimiento a la medicina tradicional | 4.0.0 (2018) |
| 2018 | 301a | Pacientes referidos del establecimiento a la medicina tradicional | 4.0.1 (2018) |
| 2019-2020 | 301a | Pacientes referidos del establecimiento a la medicina tradicional | 5.0.1 (2020) |
| 2021 | 301a | Pacientes referidos del establecimiento a la medicina tradicional | 6.0.0 (2021) |
| 2022-2023 | 301a | Pacientes referidos del establecimiento a la medicina tradicional | 6.0.1 (2022) |
| 2024-2025 | 301a | Pacientes referidos del establecimiento a la medicina tradicional | 7.0.1 (2026) |

[^datapackage]: Data Package de Pacientes referidos del establecimiento a la medicina tradicional (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
