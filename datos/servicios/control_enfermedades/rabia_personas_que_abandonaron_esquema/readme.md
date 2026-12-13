---
type: Dataset
title: "Rabia: personas que abandonaron esquema"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/control_enfermedades/rabia_personas_que_abandonaron_esquema/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/rabia_personas_que_abandonaron_esquema/datapackage.json"
    title: "Data Package de Rabia: personas que abandonaron esquema"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Rabia: personas que abandonaron esquema"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/rabia_personas_que_abandonaron_esquema/datapackage.json
      sha256: f3dcef2303e93ceafafb705e59665e9a13e0997333f20efbd772c60481bc33a8
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/rabia_personas_que_abandonaron_esquema/datapackage.json
      sha256: f3dcef2303e93ceafafb705e59665e9a13e0997333f20efbd772c60481bc33a8
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/rabia_personas_que_abandonaron_esquema/datos.parquet
      sha256: 524a604179619168a85497d9b9c5d60b77ba637f63ddf5c2a3613bffd9563157
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 17715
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
# Rabia: personas que abandonaron esquema

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | mensual |
| Municipios con registros | 224 |
| Desagregación | sexo |
| Filas | 5.494 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 1.388 |
| 2016 | 1.387 |
| 2017 | 1.675 |
| 2018 | 3.251 |
| 2019 | 2.113 |
| 2020 | 1.391 |
| 2021 | 2.101 |
| 2022 | 2.047 |
| 2023 | 2.705 |
| 2024 | 3.040 |
| 2025 | 3.475 |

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
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/rabia_personas_que_abandonaron_esquema/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/rabia_personas_que_abandonaron_esquema/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/rabia_personas_que_abandonaron_esquema/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015 | 301a | Total Nº de personas que abandonaron esquema | 3.0.1 (2016) |
| 2016 | 301a | Nº de personas que abandonaron esquema | 3.0.2 (2016) |
| 2017 | 301a | Nº de personas que abandonaron esquema | 4.0.0 (2018) |
| 2018 | 301a | Nº de personas que abandonaron esquema | 4.0.1 (2018) |
| 2019-2020 | 301a | Nº de personas que abandonaron esquema | 5.0.1 (2020) |
| 2021 | 301a | Nº de personas que abandonaron esquema | 6.0.0 (2021) |
| 2022-2023 | 301a | Nº de personas que abandonaron esquema | 6.0.1 (2022) |
| 2024-2025 | 301a | Nº de personas que abandonaron esquema | 7.0.1 (2026) |

[^datapackage]: Data Package de Rabia: personas que abandonaron esquema (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
