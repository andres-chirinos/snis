---
type: Dataset
title: "Partos atendidos por partera en servicio"
description: "Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2023. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/salud_materna_neonatal/partos_atendidos_por_partera_en_servicio/datos.parquet"
status: stable
tags:
  - "servicios"
  - "salud_materna_neonatal"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/salud_materna_neonatal/partos_atendidos_por_partera_en_servicio/datapackage.json"
    title: "Data Package de Partos atendidos por partera en servicio"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2023.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Partos atendidos por partera en servicio"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2023-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/salud_materna_neonatal/partos_atendidos_por_partera_en_servicio/datapackage.json
      sha256: 0c6602459c9f9bcc46fdc2977d4b71bb96e1eae392fa4c6fc9140a6299f890a2
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/salud_materna_neonatal/partos_atendidos_por_partera_en_servicio/datapackage.json
      sha256: 0c6602459c9f9bcc46fdc2977d4b71bb96e1eae392fa4c6fc9140a6299f890a2
      format: parquet
  distributions:
    - path: /datos/servicios/salud_materna_neonatal/partos_atendidos_por_partera_en_servicio/datos.parquet
      sha256: 435c20da8cbcc37e1646985753e0bce33e097752be48bd904fef83c3d83c3d8a
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 3714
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
# Partos atendidos por partera en servicio

Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2023. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2023 |
| Periodicidad | mensual |
| Municipios con registros | 81 |
| Desagregación | lugar |
| Filas | 185 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 105 |
| 2016 | 305 |
| 2017 | 259 |
| 2018 | 147 |
| 2019 | 7 |
| 2020 | 8 |
| 2021 | 190 |
| 2022 | 118 |
| 2023 | 129 |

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
| `lugar` | string | Dónde ocurrió la atención o el evento: dentro o fuera del establecimiento; servicio o domicilio. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/salud_materna_neonatal/partos_atendidos_por_partera_en_servicio/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/salud_materna_neonatal/partos_atendidos_por_partera_en_servicio/datos.parquet'
where gestion = 2023 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015 | 301a | Partos atendidos por partera en servicio | 3.0.1 (2016) |
| 2016 | 301a | Partos atendidos por partera en servicio | 3.0.2 (2016) |
| 2017 | 301a | Partos atendidos por partera en servicio | 4.0.0 (2018) |
| 2018 | 301a | Partos atendidos por partera en servicio | 4.0.1 (2018) |
| 2019-2020 | 301a | Partos atendidos por partera en servicio | 5.0.1 (2020) |
| 2021 | 301a | Partos atendidos por partera en servicio | 6.0.0 (2021) |
| 2022-2023 | 301a | Partos atendidos por partera en servicio | 6.0.1 (2022) |

[^datapackage]: Data Package de Partos atendidos por partera en servicio (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2023.aspx).
