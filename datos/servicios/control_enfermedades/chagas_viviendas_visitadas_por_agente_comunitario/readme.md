---
type: Dataset
title: "Chagas: viviendas visitadas por agente comunitario"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2005-2006. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/control_enfermedades/chagas_viviendas_visitadas_por_agente_comunitario/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/chagas_viviendas_visitadas_por_agente_comunitario/datapackage.json"
    title: "Data Package de Chagas: viviendas visitadas por agente comunitario"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2007.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Chagas: viviendas visitadas por agente comunitario"
  coverage:
    temporal:
      start: "2005-01-01"
      end: "2006-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/chagas_viviendas_visitadas_por_agente_comunitario/datapackage.json
      sha256: f5ca077f1edbf22429e4f3aeb27f6417dedd6ee366e11550ebd466f039df7d01
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/chagas_viviendas_visitadas_por_agente_comunitario/datapackage.json
      sha256: f5ca077f1edbf22429e4f3aeb27f6417dedd6ee366e11550ebd466f039df7d01
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/chagas_viviendas_visitadas_por_agente_comunitario/datos.parquet
      sha256: e9fe6e2112345cec18672f3232edcc8e8986d72bd5b821fb3e52e016d196511e
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 3912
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
# Chagas: viviendas visitadas por agente comunitario

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2005-2006. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2005-2006 |
| Periodicidad | mensual |
| Municipios con registros | 87 |
| Desagregación |  |
| Filas | 280 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2005 | 20.743 |
| 2006 | 13.792 |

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
from 'datos/servicios/control_enfermedades/chagas_viviendas_visitadas_por_agente_comunitario/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/chagas_viviendas_visitadas_por_agente_comunitario/datos.parquet'
where gestion = 2006 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2005-2006 | 301 | Viviendas visitadas por agente comunitario |  |

[^datapackage]: Data Package de Chagas: viviendas visitadas por agente comunitario (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2007.aspx).
