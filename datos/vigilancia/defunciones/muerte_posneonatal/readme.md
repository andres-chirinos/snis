---
type: Dataset
title: "Muerte de 28 días a menos de 1 año"
description: "Muertes por esta causa en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 302a."
resource: "/datos/vigilancia/defunciones/muerte_posneonatal/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "defunciones"
  - "perinatal e infantil"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/defunciones/muerte_posneonatal/datapackage.json"
    title: "Data Package de Muerte de 28 días a menos de 1 año"
  - id: "snis-form-302a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Muerte de 28 días a menos de 1 año"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/defunciones/muerte_posneonatal/datapackage.json
      sha256: d3b2fcfd54c2e26e6ff11a150b6bd4d8cf6fec4f09423e7b87d98b11bd0beaab
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/defunciones/muerte_posneonatal/datapackage.json
      sha256: d3b2fcfd54c2e26e6ff11a150b6bd4d8cf6fec4f09423e7b87d98b11bd0beaab
      format: parquet
  distributions:
    - path: /datos/vigilancia/defunciones/muerte_posneonatal/datos.parquet
      sha256: 8ee45e406bbf374fa5b4516decbe9e1ad59384d0ae51d9b13ac2bdfbe0a97866
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 13512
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
# Muerte de 28 días a menos de 1 año

Muertes por esta causa en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 302a.[^datapackage][^snis-form-302a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | semanal |
| Municipios con registros | 219 |
| Desagregación | sexo, lugar |
| Filas | 2.795 |

Valores de `lugar` (lugar):

- dentro (2015-2025)
- fuera (2015-2025)

Total por gestión:

| Gestión | Defunciones |
| ---: | ---: |
| 2015 | 365 |
| 2016 | 323 |
| 2017 | 352 |
| 2018 | 317 |
| 2019 | 277 |
| 2020 | 198 |
| 2021 | 252 |
| 2022 | 213 |
| 2023 | 299 |
| 2024 | 272 |
| 2025 | 257 |

## Cómo utilizar

Cada fila da el número de defunciones de un periodo, un municipio y una población. Para obtener un total, sume las filas: el dataset no tiene filas de total. Una combinación sin fila significa que no hubo registros. Las convenciones de tiempo, territorio y población están en el [catálogo](../../../README.md#cómo-leer-los-datos).

| Columna | Tipo | Descripción |
| --- | --- | --- |
| `gestion` | integer | Año calendario (gestión) del registro. |
| `semana` | integer | Semana epidemiológica, de 1 a 53. Va de domingo a sábado. |
| `fecha_inicio` | date | Primer día de la semana o del mes. |
| `departamento` | string | Nombre del departamento. |
| `municipio` | string | Nombre del municipio. |
| `municipio_codigo` | string | Código del municipio, 6 dígitos: departamento (2), provincia (2) y municipio (2). |
| `sexo` | string | mujer u hombre. |
| `lugar` | string | Dónde ocurrió la atención o el evento: dentro o fuera del establecimiento; servicio o domicilio. |
| `defunciones` | integer | Número de defunciones en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(defunciones) as defunciones
from 'datos/vigilancia/defunciones/muerte_posneonatal/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(defunciones) as defunciones
from 'datos/vigilancia/defunciones/muerte_posneonatal/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(defunciones) as defunciones
from 'datos/vigilancia/defunciones/muerte_posneonatal/datos.parquet'
where gestion = 2025 group by all order by defunciones desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015 | 302a | Muerte de 28 días a menor de 1 año | 3.0.1 (2016) |
| 2016 | 302a | Muerte de 28 días a menor de 1 año | 3.0.2 (2016) |
| 2017 | 302a | Muerte de 28 días a menor de 1 año | 4.0.0 (2018) |
| 2018 | 302a | Muerte de 28 días a menor de 1 año | 4.0.1 (2018) |
| 2019-2020 | 302a | Muerte de 28 días a menor de 1 año | 5.0.1 (2020) |
| 2021 | 302a | Muerte de 28 días a menor de 1 año | 6.0.0 (2021) |
| 2022-2023 | 302a | Muerte de 28 días a menor de 1 año | 6.0.1 (2022) |
| 2024-2025 | 302a | 7. Muerte de 28 días a menor de 1 año | 7.0.1 (2026) |

[^datapackage]: Data Package de Muerte de 28 días a menos de 1 año (`datapackage.json`).
[^snis-form-302a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx).
