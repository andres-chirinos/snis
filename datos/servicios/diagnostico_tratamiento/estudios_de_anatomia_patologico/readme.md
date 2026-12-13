---
type: Dataset
title: "Estudios de anatomía patologico"
description: "Estudios y procedimientos realizados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301b."
resource: "/datos/servicios/diagnostico_tratamiento/estudios_de_anatomia_patologico/datos.parquet"
status: stable
tags:
  - "servicios"
  - "diagnostico_tratamiento"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/diagnostico_tratamiento/estudios_de_anatomia_patologico/datapackage.json"
    title: "Data Package de Estudios de anatomía patologico"
  - id: "snis-form-301b"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301b_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301b"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Estudios de anatomía patologico"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/diagnostico_tratamiento/estudios_de_anatomia_patologico/datapackage.json
      sha256: 5450cf4f4186595dc1741228318280b97e7d395fec46ce130e52af316338aae1
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/diagnostico_tratamiento/estudios_de_anatomia_patologico/datapackage.json
      sha256: 5450cf4f4186595dc1741228318280b97e7d395fec46ce130e52af316338aae1
      format: parquet
  distributions:
    - path: /datos/servicios/diagnostico_tratamiento/estudios_de_anatomia_patologico/datos.parquet
      sha256: 8d1a5a4a91ea7881851ec9ead8ef102f934356b4aa9de1a7094115495e63df9f
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 14536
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
# Estudios de anatomía patologico

Estudios y procedimientos realizados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301b.[^datapackage][^snis-form-301b]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | mensual |
| Municipios con registros | 32 |
| Desagregación | sexo, servicio |
| Filas | 3.845 |

Valores de `servicio` (servicio):

- consulta externa (2024-2025)
- emergencia (2024-2025)
- internación (2024-2025)
- quirófano (2024-2025)

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 488.436 |
| 2016 | 204.768 |
| 2017 | 202.031 |
| 2018 | 159.052 |
| 2019 | 152.769 |
| 2020 | 89.390 |
| 2021 | 139.144 |
| 2022 | 213.894 |
| 2023 | 363.600 |
| 2024 | 243.314 |
| 2025 | 224.152 |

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
from 'datos/servicios/diagnostico_tratamiento/estudios_de_anatomia_patologico/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/diagnostico_tratamiento/estudios_de_anatomia_patologico/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/diagnostico_tratamiento/estudios_de_anatomia_patologico/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015-2025 | 301b | Nª de Estudios de Anatomía Patologico |  |

[^datapackage]: Data Package de Estudios de anatomía patologico (`datapackage.json`).
[^snis-form-301b]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301b (https://estadisticas.minsalud.gob.bo/Reportes/Form_301b_2025.aspx).
