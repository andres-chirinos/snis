---
type: Dataset
title: "Otros eventos de excepción"
description: "Eventos y personas afectadas en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2010-2025. Fuente: SNIS, formularios 302, 302a."
resource: "/datos/vigilancia/emergencias/emergencia_otra/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "emergencias"
  - "emergencia"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/emergencias/emergencia_otra/datapackage.json"
    title: "Data Package de Otros eventos de excepción"
  - id: "snis-form-302"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302"
  - id: "snis-form-302a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Otros eventos de excepción"
  coverage:
    temporal:
      start: "2010-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/emergencias/emergencia_otra/datapackage.json
      sha256: 60d5d7cc37cd1e698ef050f16d1c190c3a91219558dddbff69d72b4eb35fd058
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/emergencias/emergencia_otra/datapackage.json
      sha256: 60d5d7cc37cd1e698ef050f16d1c190c3a91219558dddbff69d72b4eb35fd058
      format: parquet
  distributions:
    - path: /datos/vigilancia/emergencias/emergencia_otra/datos.parquet
      sha256: d6734c7e95dc55cdfe86c40adff62aa4576b0898f6b56c3a9f812c030e0eb6d2
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 6606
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
# Otros eventos de excepción

Eventos y personas afectadas en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2010-2025. Fuente: SNIS, formularios 302, 302a.[^datapackage][^snis-form-302][^snis-form-302a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2010-2025 |
| Periodicidad | semanal |
| Municipios con registros | 143 |
| Desagregación | medida |
| Filas | 488 |

Valores de `medida` (medida):

- eventos (2010-2015, 2024-2025)
- personas_afectadas (2010-2015, 2024-2025)
- personas_fallecidas (2010-2015, 2024-2025)
- pacientes_atendidos (2025)
- personas_damnificadas (2025)

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2010 | 5.005 |
| 2011 | 1.816 |
| 2012 | 1.213 |
| 2013 | 1.828 |
| 2014 | 2.374 |
| 2015 | 894 |
| 2016 | 1.647 |
| 2017 | 2.804 |
| 2018 | 363 |
| 2019 | 894 |
| 2020 | 2.136 |
| 2021 | 313 |
| 2022 | 570 |
| 2023 | 4.549 |
| 2024 | 2.025 |
| 2025 | 273 |

## Cómo utilizar

Cada fila da el número de cantidad de un periodo, un municipio y una población. Para obtener un total, sume las filas: el dataset no tiene filas de total. Una combinación sin fila significa que no hubo registros. Las convenciones de tiempo, territorio y población están en el [catálogo](../../../README.md#cómo-leer-los-datos).

| Columna | Tipo | Descripción |
| --- | --- | --- |
| `gestion` | integer | Año calendario (gestión) del registro. |
| `semana` | integer | Semana epidemiológica, de 1 a 53. Va de domingo a sábado. |
| `fecha_inicio` | date | Primer día de la semana o del mes. |
| `departamento` | string | Nombre del departamento. |
| `municipio` | string | Nombre del municipio. |
| `municipio_codigo` | string | Código del municipio, 6 dígitos: departamento (2), provincia (2) y municipio (2). |
| `medida` | string | Qué se cuenta: eventos, personas afectadas, fallecidas, damnificadas o pacientes atendidos. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/vigilancia/emergencias/emergencia_otra/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/vigilancia/emergencias/emergencia_otra/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2010-2013 | 302 | Otros de excepción | 1.0.4 (2013) |
| 2014 | 302 | Otros de excepción | 2.0.0 (2014) |
| 2015 | 302a | Otros de excepción |  |
| 2016 | 302a | Otros de excepción | 3.0.2 (2016) |
| 2017 | 302a | Otros de excepción | 4.0.0 (2018) |
| 2018 | 302a | Otros de excepción | 4.0.1 (2018) |
| 2019-2020 | 302a | Otros de excepción | 5.0.1 (2020) |
| 2021 | 302a | Otros de excepción | 6.0.0 (2021) |
| 2022-2023 | 302a | Otros de excepción | 6.0.1 (2022) |
| 2024 | 302a | Otros de excepción |  |
| 2025 | 302a | 10. Otros de excepción | 7.0.1 (2026) |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- Algunas variables no tienen columnas de detalle con valores, sólo el total: se publica el total, sin desagregación.

[^datapackage]: Data Package de Otros eventos de excepción (`datapackage.json`).
[^snis-form-302]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302 (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2014_2.aspx).
[^snis-form-302a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx).
