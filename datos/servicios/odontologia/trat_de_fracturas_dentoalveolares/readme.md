---
type: Dataset
title: "Trat. de fracturas dentoalveolares"
description: "Atenciones registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/odontologia/trat_de_fracturas_dentoalveolares/datos.parquet"
status: stable
tags:
  - "servicios"
  - "odontologia"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/odontologia/trat_de_fracturas_dentoalveolares/datapackage.json"
    title: "Data Package de Trat. de fracturas dentoalveolares"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Trat. de fracturas dentoalveolares"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/odontologia/trat_de_fracturas_dentoalveolares/datapackage.json
      sha256: e4379c676310b48a5227cd4d03fe5f9568640080273e4a63448a219ac3ba2b93
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/odontologia/trat_de_fracturas_dentoalveolares/datapackage.json
      sha256: e4379c676310b48a5227cd4d03fe5f9568640080273e4a63448a219ac3ba2b93
      format: parquet
  distributions:
    - path: /datos/servicios/odontologia/trat_de_fracturas_dentoalveolares/datos.parquet
      sha256: cacd37b293c3a386d907ae0672a3a36e9a3b0a11ae777bdfdabf60676b862d3f
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 18949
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
# Trat. de fracturas dentoalveolares

Atenciones registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | mensual |
| Municipios con registros | 140 |
| Desagregación | sexo, edad |
| Filas | 4.668 |

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2015-2025 | <5, 5-13, 14-19, 20-59, 60+ |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 2.542 |
| 2016 | 2.977 |
| 2017 | 3.321 |
| 2018 | 2.409 |
| 2019 | 3.389 |
| 2020 | 989 |
| 2021 | 1.684 |
| 2022 | 2.016 |
| 2023 | 2.730 |
| 2024 | 2.990 |
| 2025 | 3.214 |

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
| `edad_desde` | number | Edad mínima de la banda, en años (6 meses = 0,5). |
| `edad_hasta` | number | Edad máxima de la banda, en años, sin incluir. Vacía si la banda no tiene límite. |
| `edad_grupo` | string | Banda de edad en texto corto: "<6m" (menos de 6 meses), "1-4", "60+". |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/odontologia/trat_de_fracturas_dentoalveolares/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/odontologia/trat_de_fracturas_dentoalveolares/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/odontologia/trat_de_fracturas_dentoalveolares/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015 | 301a | Trat. de Fracturas dentoalveolares | 3.0.1 (2016) |
| 2016 | 301a | Trat. de Fracturas dentoalveolares | 3.0.2 (2016) |
| 2017 | 301a | Trat. de Fracturas dentoalveolares | 4.0.0 (2018) |
| 2018 | 301a | Trat. de Fracturas dentoalveolares | 4.0.1 (2018) |
| 2019-2020 | 301a | Trat. de Fracturas dentoalveolares | 5.0.1 (2020) |
| 2021 | 301a | Trat. de Fracturas dentoalveolares | 6.0.0 (2021) |
| 2022-2024 | 301a | Trat. de Fracturas dentoalveolares | 6.0.1 (2022) |
| 2025 | 301a | Trat. de Fracturas dentoalveolares | 7.0.1 anterior (2026) |

[^datapackage]: Data Package de Trat. de fracturas dentoalveolares (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
