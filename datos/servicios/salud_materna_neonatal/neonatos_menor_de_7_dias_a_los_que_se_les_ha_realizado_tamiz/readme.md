---
type: Dataset
title: "Neonatos (menor de 7 dias) a los que se les ha realizado tamizaje neonatal temprano"
description: "Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/salud_materna_neonatal/neonatos_menor_de_7_dias_a_los_que_se_les_ha_realizado_tamiz/datos.parquet"
status: stable
tags:
  - "servicios"
  - "salud_materna_neonatal"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/salud_materna_neonatal/neonatos_menor_de_7_dias_a_los_que_se_les_ha_realizado_tamiz/datapackage.json"
    title: "Data Package de Neonatos (menor de 7 dias) a los que se les ha realizado tamizaje neonatal temprano"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Neonatos (menor de 7 dias) a los que se les ha realizado tamizaje neonatal temprano"
  coverage:
    temporal:
      start: "2024-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/salud_materna_neonatal/neonatos_menor_de_7_dias_a_los_que_se_les_ha_realizado_tamiz/datapackage.json
      sha256: c1c06576c52b53f1258b9376f7d9dba8a95c5a159a2b4b0e11c34d7075d8089c
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/salud_materna_neonatal/neonatos_menor_de_7_dias_a_los_que_se_les_ha_realizado_tamiz/datapackage.json
      sha256: c1c06576c52b53f1258b9376f7d9dba8a95c5a159a2b4b0e11c34d7075d8089c
      format: parquet
  distributions:
    - path: /datos/servicios/salud_materna_neonatal/neonatos_menor_de_7_dias_a_los_que_se_les_ha_realizado_tamiz/datos.parquet
      sha256: eaaa4bd3663dbee7a2a1977285964f42f8edce12a02ce7a07ccd7d617c4715cc
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 12350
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
# Neonatos (menor de 7 dias) a los que se les ha realizado tamizaje neonatal temprano

Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2024-2025 |
| Periodicidad | mensual |
| Municipios con registros | 177 |
| Desagregación | sexo |
| Filas | 4.388 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2024 | 34.357 |
| 2025 | 44.769 |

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
from 'datos/servicios/salud_materna_neonatal/neonatos_menor_de_7_dias_a_los_que_se_les_ha_realizado_tamiz/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/salud_materna_neonatal/neonatos_menor_de_7_dias_a_los_que_se_les_ha_realizado_tamiz/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/salud_materna_neonatal/neonatos_menor_de_7_dias_a_los_que_se_les_ha_realizado_tamiz/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2024-2025 | 301a | 1. Nro de Neonatos (menor de 7 dias) a los que se les ha realizado Tamizaje Neonatal Temprano | 7.0.1 (2026) |

[^datapackage]: Data Package de Neonatos (menor de 7 dias) a los que se les ha realizado tamizaje neonatal temprano (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
