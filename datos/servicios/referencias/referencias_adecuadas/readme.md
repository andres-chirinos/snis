---
type: Dataset
title: "Referencias adecuadas"
description: "Pacientes o referencias registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301b."
resource: "/datos/servicios/referencias/referencias_adecuadas/datos.parquet"
status: stable
tags:
  - "servicios"
  - "referencias"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/referencias/referencias_adecuadas/datapackage.json"
    title: "Data Package de Referencias adecuadas"
  - id: "snis-form-301b"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301b_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301b"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Referencias adecuadas"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/referencias/referencias_adecuadas/datapackage.json
      sha256: b6a1ac887cded31bbcd576b548a2b4af3c4052a9e4e9b521607d1058260b850f
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/referencias/referencias_adecuadas/datapackage.json
      sha256: b6a1ac887cded31bbcd576b548a2b4af3c4052a9e4e9b521607d1058260b850f
      format: parquet
  distributions:
    - path: /datos/servicios/referencias/referencias_adecuadas/datos.parquet
      sha256: 44f20418d271dd0329a2b20379d4f40afc20fcf897fb5689cfbd6d90191dc9d7
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 27332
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
# Referencias adecuadas

Pacientes o referencias registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301b.[^datapackage][^snis-form-301b]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | mensual |
| Municipios con registros | 86 |
| Desagregación | sexo, servicio |
| Filas | 8.076 |

Valores de `servicio` (servicio):

- consulta externa (2024-2025)
- emergencia (2024-2025)
- internación (2024-2025)

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 26.790 |
| 2016 | 36.429 |
| 2017 | 32.238 |
| 2018 | 24.951 |
| 2019 | 55.243 |
| 2020 | 42.683 |
| 2021 | 46.553 |
| 2022 | 84.522 |
| 2023 | 125.359 |
| 2024 | 197.232 |
| 2025 | 205.465 |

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
from 'datos/servicios/referencias/referencias_adecuadas/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/referencias/referencias_adecuadas/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/referencias/referencias_adecuadas/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015-2025 | 301b | N° de referencias adecuadas |  |

[^datapackage]: Data Package de Referencias adecuadas (`datapackage.json`).
[^snis-form-301b]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301b (https://estadisticas.minsalud.gob.bo/Reportes/Form_301b_2025.aspx).
