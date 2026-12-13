---
type: Dataset
title: "Comunidades que participaron en el CAI de sector"
description: "Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2004-2009. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/gestion_comunidad/comunidades_que_participaron_en_el_cai_de_sector/datos.parquet"
status: stable
tags:
  - "servicios"
  - "gestion_comunidad"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/gestion_comunidad/comunidades_que_participaron_en_el_cai_de_sector/datapackage.json"
    title: "Data Package de Comunidades que participaron en el CAI de sector"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2009.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Comunidades que participaron en el CAI de sector"
  coverage:
    temporal:
      start: "2004-01-01"
      end: "2009-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/gestion_comunidad/comunidades_que_participaron_en_el_cai_de_sector/datapackage.json
      sha256: 7baa7739741c76334b611b73026149acacafc85d4756e0f11e07131b52b8220a
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/gestion_comunidad/comunidades_que_participaron_en_el_cai_de_sector/datapackage.json
      sha256: 7baa7739741c76334b611b73026149acacafc85d4756e0f11e07131b52b8220a
      format: parquet
  distributions:
    - path: /datos/servicios/gestion_comunidad/comunidades_que_participaron_en_el_cai_de_sector/datos.parquet
      sha256: ae6580386338a9111e8cef4e7bcb60f00f2dbda1dc131b38fed0590c38c02e31
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 32302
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
# Comunidades que participaron en el CAI de sector

Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2004-2009. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2004-2009 |
| Periodicidad | mensual |
| Municipios con registros | 323 |
| Desagregación |  |
| Filas | 9.104 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2004 | 14.836 |
| 2005 | 15.215 |
| 2006 | 17.155 |
| 2007 | 15.997 |
| 2008 | 15.359 |
| 2009 | 15.456 |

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
from 'datos/servicios/gestion_comunidad/comunidades_que_participaron_en_el_cai_de_sector/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/gestion_comunidad/comunidades_que_participaron_en_el_cai_de_sector/datos.parquet'
where gestion = 2009 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2004 | 301 | Nº de comunidades que participaron en el CAI de se |  |
| 2005-2007 | 301 | Nº de comunidades que participaron en el CAI d |  |
| 2008 | 301 | Nº de comunidades que participaron en el CAI de se | 1.0.4 (2013) |
| 2009 | 301 | Nº de comunidades que participaron en el CAI de sector | 1.0.4 (2013) |

[^datapackage]: Data Package de Comunidades que participaron en el CAI de sector (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2009.aspx).
