---
type: Dataset
title: "Antirrábica canina"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2009. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/control_enfermedades/antirrabica_canina/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/antirrabica_canina/datapackage.json"
    title: "Data Package de Antirrábica canina"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2009.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Antirrábica canina"
  coverage:
    temporal:
      start: "2001-01-01"
      end: "2009-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/antirrabica_canina/datapackage.json
      sha256: b1cd33277a91ce778bd1b7f09630ac5c995209adc4267bff1d8ec1e61a13acce
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/antirrabica_canina/datapackage.json
      sha256: b1cd33277a91ce778bd1b7f09630ac5c995209adc4267bff1d8ec1e61a13acce
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/antirrabica_canina/datos.parquet
      sha256: 65ce3b75ca3cd47168ea9a9839137e57a77a4ed67699459cc3b51daca3996c81
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 63028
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
# Antirrábica canina

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2009. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2001-2009 |
| Periodicidad | mensual |
| Municipios con registros | 325 |
| Desagregación |  |
| Filas | 14.806 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2001 | 1.136.208 |
| 2002 | 680.812 |
| 2003 | 767.999 |
| 2004 | 925.370 |
| 2005 | 1.459.357 |
| 2006 | 1.675.494 |
| 2007 | 1.856.202 |
| 2008 | 2.260.586 |
| 2009 | 2.206.375 |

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
from 'datos/servicios/control_enfermedades/antirrabica_canina/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/antirrabica_canina/datos.parquet'
where gestion = 2009 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2001-2009 | 301 | Antirrábica canina |  |

[^datapackage]: Data Package de Antirrábica canina (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2009.aspx).
