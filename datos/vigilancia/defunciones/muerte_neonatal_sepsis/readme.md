---
type: Dataset
title: "Muerte en menores de 28 días por sepsis"
description: "Muertes por esta causa en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 302a."
resource: "/datos/vigilancia/defunciones/muerte_neonatal_sepsis/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "defunciones"
  - "perinatal e infantil"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/defunciones/muerte_neonatal_sepsis/datapackage.json"
    title: "Data Package de Muerte en menores de 28 días por sepsis"
  - id: "snis-form-302a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Muerte en menores de 28 días por sepsis"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/defunciones/muerte_neonatal_sepsis/datapackage.json
      sha256: 1745d8bcd486ebce5ec501c1e644d4750b98bc8bf751e28e8cfe4f26e5367a58
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/defunciones/muerte_neonatal_sepsis/datapackage.json
      sha256: 1745d8bcd486ebce5ec501c1e644d4750b98bc8bf751e28e8cfe4f26e5367a58
      format: parquet
  distributions:
    - path: /datos/vigilancia/defunciones/muerte_neonatal_sepsis/datos.parquet
      sha256: 011b2a0f78ae716dde7c9707b610aa13aeb5a2add65d74bf591b45bfe3de75be
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 8262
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
# Muerte en menores de 28 días por sepsis

Muertes por esta causa en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 302a.[^datapackage][^snis-form-302a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | semanal |
| Municipios con registros | 80 |
| Desagregación | sexo, lugar |
| Filas | 1.460 |

Valores de `lugar` (lugar):

- dentro (2015-2025)
- fuera (2015-2025)

Total por gestión:

| Gestión | Defunciones |
| ---: | ---: |
| 2015 | 168 |
| 2016 | 171 |
| 2017 | 148 |
| 2018 | 164 |
| 2019 | 142 |
| 2020 | 156 |
| 2021 | 188 |
| 2022 | 163 |
| 2023 | 195 |
| 2024 | 135 |
| 2025 | 126 |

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
from 'datos/vigilancia/defunciones/muerte_neonatal_sepsis/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(defunciones) as defunciones
from 'datos/vigilancia/defunciones/muerte_neonatal_sepsis/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(defunciones) as defunciones
from 'datos/vigilancia/defunciones/muerte_neonatal_sepsis/datos.parquet'
where gestion = 2025 group by all order by defunciones desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015 | 302a | Muerte menor de 28 días por sepsis | 3.0.1 (2016) |
| 2016 | 302a | Muerte menor de 28 días por sepsis | 3.0.2 (2016) |
| 2017 | 302a | Muerte menor de 28 días por sepsis | 4.0.0 (2018) |
| 2018 | 302a | Muerte menor de 28 días por sepsis | 4.0.1 (2018) |
| 2019-2020 | 302a | Muerte menor de 28 días por sepsis | 5.0.1 (2020) |
| 2021 | 302a | Muerte menor de 28 días por sepsis | 6.0.0 (2021) |
| 2022-2023 | 302a | Muerte menor de 28 días por sepsis | 6.0.1 (2022) |
| 2024-2025 | 302a | 4. Muerte menor de 28 días por sepsis | 7.0.1 (2026) |

[^datapackage]: Data Package de Muerte en menores de 28 días por sepsis (`datapackage.json`).
[^snis-form-302a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx).
