---
type: Dataset
title: "Pacientes referidos de la comunidad o medicina tradicional"
description: "Pacientes o referencias registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2010-2025. Fuente: SNIS, formularios 301, 301a."
resource: "/datos/servicios/referencias/pacientes_derivados_de_la_comunidad_o_medicina_tradicional/datos.parquet"
status: stable
tags:
  - "servicios"
  - "referencias"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/referencias/pacientes_derivados_de_la_comunidad_o_medicina_tradicional/datapackage.json"
    title: "Data Package de Pacientes referidos de la comunidad o medicina tradicional"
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
      es: "Pacientes referidos de la comunidad o medicina tradicional"
  coverage:
    temporal:
      start: "2010-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/referencias/pacientes_derivados_de_la_comunidad_o_medicina_tradicional/datapackage.json
      sha256: 87be9acd689df3a41d33cd45a847f72aec712196ecfc056ea284f7c50b307f23
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/referencias/pacientes_derivados_de_la_comunidad_o_medicina_tradicional/datapackage.json
      sha256: 87be9acd689df3a41d33cd45a847f72aec712196ecfc056ea284f7c50b307f23
      format: parquet
  distributions:
    - path: /datos/servicios/referencias/pacientes_derivados_de_la_comunidad_o_medicina_tradicional/datos.parquet
      sha256: 0180289fcf8d8f49aeb047fdc915e3b3f90ed9dbeb07db2d9fc0dd629af42564
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 20737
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
# Pacientes referidos de la comunidad o medicina tradicional

Pacientes o referencias registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2010-2025. Fuente: SNIS, formularios 301, 301a.[^datapackage][^snis-form-301][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2010-2025 |
| Periodicidad | mensual |
| Municipios con registros | 257 |
| Desagregación |  |
| Filas | 5.440 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2010 | 1.816 |
| 2011 | 1.598 |
| 2012 | 2.171 |
| 2013 | 1.969 |
| 2014 | 2.052 |
| 2015 | 1.779 |
| 2016 | 8.211 |
| 2017 | 5.492 |
| 2018 | 11.185 |
| 2019 | 8.700 |
| 2020 | 2.933 |
| 2021 | 2.031 |
| 2022 | 1.767 |
| 2023 | 1.375 |
| 2024 | 1.263 |
| 2025 | 1.124 |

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
from 'datos/servicios/referencias/pacientes_derivados_de_la_comunidad_o_medicina_tradicional/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/referencias/pacientes_derivados_de_la_comunidad_o_medicina_tradicional/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2010-2013 | 301 | Pacientes derivados de la comunidad o medicina tradicional | 1.0.4 (2013) |
| 2014 | 301 | 2.2 Pacientes derivados de la comunidad o medicina tradicional | 2.0.0 (2014) |
| 2015 | 301a | Pacientes derivados de la comunidad o medicina tradicional | 3.0.1 (2016) |
| 2016 | 301a | Pacientes derivados de la comunidad o medicina tradicional | 3.0.2 (2016) |
| 2017 | 301a | Pacientes derivados de la comunidad o medicina tradicional | 4.0.0 (2018) |
| 2018 | 301a | Pacientes derivados de la comunidad o medicina tradicional | 4.0.1 (2018) |
| 2019-2020 | 301a | Pacientes derivados de la comunidad o medicina tradicional | 5.0.1 (2020) |
| 2021 | 301a | Pacientes derivados de la comunidad o medicina tradicional | 6.0.0 (2021) |
| 2022-2023 | 301a | Pacientes derivados de la comunidad o medicina tradicional | 6.0.1 (2022) |
| 2024-2025 | 301a | Pacientes referidos de la comunidad o medicina tradicional | 7.0.1 (2026) |

[^datapackage]: Data Package de Pacientes referidos de la comunidad o medicina tradicional (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
