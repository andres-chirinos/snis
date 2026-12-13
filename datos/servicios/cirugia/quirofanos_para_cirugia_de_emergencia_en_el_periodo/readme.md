---
type: Dataset
title: "Quirofanos para cirugia de emergencia en el periodo"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 301b."
resource: "/datos/servicios/cirugia/quirofanos_para_cirugia_de_emergencia_en_el_periodo/datos.parquet"
status: stable
tags:
  - "servicios"
  - "cirugia"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/cirugia/quirofanos_para_cirugia_de_emergencia_en_el_periodo/datapackage.json"
    title: "Data Package de Quirofanos para cirugia de emergencia en el periodo"
  - id: "snis-form-301b"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301b_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301b"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Quirofanos para cirugia de emergencia en el periodo"
  coverage:
    temporal:
      start: "2024-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/cirugia/quirofanos_para_cirugia_de_emergencia_en_el_periodo/datapackage.json
      sha256: 0c7e4a8441c539dd493d4d09ecf6501698a2fbf8042b16e773f5aa790a51083f
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/cirugia/quirofanos_para_cirugia_de_emergencia_en_el_periodo/datapackage.json
      sha256: 0c7e4a8441c539dd493d4d09ecf6501698a2fbf8042b16e773f5aa790a51083f
      format: parquet
  distributions:
    - path: /datos/servicios/cirugia/quirofanos_para_cirugia_de_emergencia_en_el_periodo/datos.parquet
      sha256: 757ee4258ea96e719164a71ccd66d997be4725f1efd90994647435b507379de3
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 5256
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
# Quirofanos para cirugia de emergencia en el periodo

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 301b.[^datapackage][^snis-form-301b]

## Qué es

| | |
| --- | --- |
| Gestiones | 2024-2025 |
| Periodicidad | mensual |
| Municipios con registros | 66 |
| Desagregación |  |
| Filas | 1.142 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2024 | 3.221 |
| 2025 | 3.909 |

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
from 'datos/servicios/cirugia/quirofanos_para_cirugia_de_emergencia_en_el_periodo/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/cirugia/quirofanos_para_cirugia_de_emergencia_en_el_periodo/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2024-2025 | 301b | Nº de quirofanos para cirugia de emergencia en el periodo |  |

[^datapackage]: Data Package de Quirofanos para cirugia de emergencia en el periodo (`datapackage.json`).
[^snis-form-301b]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301b (https://estadisticas.minsalud.gob.bo/Reportes/Form_301b_2025.aspx).
