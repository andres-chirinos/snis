---
type: Dataset
title: "Personas con discapacidad atendidas en la comunidad"
description: "Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2021-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/gestion_comunidad/personas_con_discapacidad_atendidas_en_la_comunidad/datos.parquet"
status: stable
tags:
  - "servicios"
  - "gestion_comunidad"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/gestion_comunidad/personas_con_discapacidad_atendidas_en_la_comunidad/datapackage.json"
    title: "Data Package de Personas con discapacidad atendidas en la comunidad"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Personas con discapacidad atendidas en la comunidad"
  coverage:
    temporal:
      start: "2021-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/gestion_comunidad/personas_con_discapacidad_atendidas_en_la_comunidad/datapackage.json
      sha256: 3d0035760a645f14c83a9c64e9e689c51b270f6c82553ae737f906722f035a0d
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/gestion_comunidad/personas_con_discapacidad_atendidas_en_la_comunidad/datapackage.json
      sha256: 3d0035760a645f14c83a9c64e9e689c51b270f6c82553ae737f906722f035a0d
      format: parquet
  distributions:
    - path: /datos/servicios/gestion_comunidad/personas_con_discapacidad_atendidas_en_la_comunidad/datos.parquet
      sha256: b144cf98e8a23b7504539060295a504ad4713274f830c91405ed8843122b5e41
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 26231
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
# Personas con discapacidad atendidas en la comunidad

Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2021-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2021-2025 |
| Periodicidad | mensual |
| Municipios con registros | 317 |
| Desagregación |  |
| Filas | 7.898 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2021 | 2.255 |
| 2022 | 5.334 |
| 2023 | 10.387 |
| 2024 | 15.832 |
| 2025 | 17.629 |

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
from 'datos/servicios/gestion_comunidad/personas_con_discapacidad_atendidas_en_la_comunidad/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/gestion_comunidad/personas_con_discapacidad_atendidas_en_la_comunidad/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2021 | 301a | Nº de Personas con Discapacidad atendidas en la comunidad | 6.0.0 (2021) |
| 2022-2023 | 301a | Nº de Personas con Discapacidad atendidas en la comunidad | 6.0.1 (2022) |
| 2024-2025 | 301a | Nº de Personas con Discapacidad atendidas en la comunidad | 7.0.1 (2026) |

[^datapackage]: Data Package de Personas con discapacidad atendidas en la comunidad (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
