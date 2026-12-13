---
type: Dataset
title: "Beneficiarias (madres) nuevas del bono juana azurduy"
description: "Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2010-2014. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/gestion_comunidad/beneficiarias_madres_nuevas_del_bono_juana_azurduy/datos.parquet"
status: stable
tags:
  - "servicios"
  - "gestion_comunidad"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/gestion_comunidad/beneficiarias_madres_nuevas_del_bono_juana_azurduy/datapackage.json"
    title: "Data Package de Beneficiarias (madres) nuevas del bono juana azurduy"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Beneficiarias (madres) nuevas del bono juana azurduy"
  coverage:
    temporal:
      start: "2010-01-01"
      end: "2014-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/gestion_comunidad/beneficiarias_madres_nuevas_del_bono_juana_azurduy/datapackage.json
      sha256: 78a2607d5e3dedab32b30762a10d2f0ca071e43833236b4dae78b22c21509c58
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/gestion_comunidad/beneficiarias_madres_nuevas_del_bono_juana_azurduy/datapackage.json
      sha256: 78a2607d5e3dedab32b30762a10d2f0ca071e43833236b4dae78b22c21509c58
      format: parquet
  distributions:
    - path: /datos/servicios/gestion_comunidad/beneficiarias_madres_nuevas_del_bono_juana_azurduy/datos.parquet
      sha256: 09f860a2131ed57342b6e4680ef1f27caa5b05adc6b7cf5b96c1821085e7af9b
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 39611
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
# Beneficiarias (madres) nuevas del bono juana azurduy

Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2010-2014. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2010-2014 |
| Periodicidad | mensual |
| Municipios con registros | 339 |
| Desagregación |  |
| Filas | 13.535 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2010 | 60.599 |
| 2011 | 74.158 |
| 2012 | 61.728 |
| 2013 | 76.271 |
| 2014 | 67.722 |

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
from 'datos/servicios/gestion_comunidad/beneficiarias_madres_nuevas_del_bono_juana_azurduy/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/gestion_comunidad/beneficiarias_madres_nuevas_del_bono_juana_azurduy/datos.parquet'
where gestion = 2014 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2010-2013 | 301 | N° de beneficiarias (madres) nuevas del bono Juana Azurduy | 1.0.4 (2013) |
| 2014 | 301 | 10.5. N° de beneficiarias (madres) nuevas del bono Juana Azurduy | 2.0.0 (2014) |

[^datapackage]: Data Package de Beneficiarias (madres) nuevas del bono juana azurduy (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
