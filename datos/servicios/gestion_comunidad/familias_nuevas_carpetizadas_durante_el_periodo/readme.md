---
type: Dataset
title: "Familias nuevas carpetizadas durante el periódo"
description: "Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/gestion_comunidad/familias_nuevas_carpetizadas_durante_el_periodo/datos.parquet"
status: stable
tags:
  - "servicios"
  - "gestion_comunidad"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/gestion_comunidad/familias_nuevas_carpetizadas_durante_el_periodo/datapackage.json"
    title: "Data Package de Familias nuevas carpetizadas durante el periódo"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Familias nuevas carpetizadas durante el periódo"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/gestion_comunidad/familias_nuevas_carpetizadas_durante_el_periodo/datapackage.json
      sha256: 4c0c85d7f3cfb29ccc7aaf0e04e588d519906ad3999219a6b0d31465c261b104
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/gestion_comunidad/familias_nuevas_carpetizadas_durante_el_periodo/datapackage.json
      sha256: 4c0c85d7f3cfb29ccc7aaf0e04e588d519906ad3999219a6b0d31465c261b104
      format: parquet
  distributions:
    - path: /datos/servicios/gestion_comunidad/familias_nuevas_carpetizadas_durante_el_periodo/datos.parquet
      sha256: 9e52fb5914f1ca4bd658aa66eff4ed04bd8df8bdc499f647991bc6d2c09662b1
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 79509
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
# Familias nuevas carpetizadas durante el periódo

Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | mensual |
| Municipios con registros | 342 |
| Desagregación |  |
| Filas | 26.868 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 207.580 |
| 2016 | 182.760 |
| 2017 | 126.057 |
| 2018 | 95.346 |
| 2019 | 65.576 |
| 2020 | 54.045 |
| 2021 | 82.554 |
| 2022 | 155.350 |
| 2023 | 195.323 |
| 2024 | 174.180 |
| 2025 | 158.324 |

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
from 'datos/servicios/gestion_comunidad/familias_nuevas_carpetizadas_durante_el_periodo/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/gestion_comunidad/familias_nuevas_carpetizadas_durante_el_periodo/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015 | 301a | Nº de familias nuevas carpetizadas durante el periódo | 3.0.1 (2016) |
| 2016 | 301a | Nº de familias nuevas carpetizadas durante el periódo | 3.0.2 (2016) |
| 2017 | 301a | Nº de familias nuevas carpetizadas durante el periódo | 4.0.0 (2018) |
| 2018 | 301a | Nº de familias nuevas carpetizadas durante el periódo | 4.0.1 (2018) |
| 2019-2020 | 301a | Nº de familias nuevas carpetizadas durante el periódo | 5.0.1 (2020) |
| 2021 | 301a | Nº de familias nuevas carpetizadas durante el periódo | 6.0.0 (2021) |
| 2022-2023 | 301a | Nº de familias nuevas carpetizadas durante el periódo | 6.0.1 (2022) |
| 2024-2025 | 301a | Nº de familias nuevas carpetizadas durante el periódo | 7.0.1 (2026) |

[^datapackage]: Data Package de Familias nuevas carpetizadas durante el periódo (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
