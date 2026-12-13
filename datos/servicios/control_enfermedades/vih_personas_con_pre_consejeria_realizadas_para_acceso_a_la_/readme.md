---
type: Dataset
title: "VIH: personas con pre-consejeria realizadas para acceso a la prueba rápida"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2010-2014. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/control_enfermedades/vih_personas_con_pre_consejeria_realizadas_para_acceso_a_la_/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/vih_personas_con_pre_consejeria_realizadas_para_acceso_a_la_/datapackage.json"
    title: "Data Package de VIH: personas con pre-consejeria realizadas para acceso a la prueba rápida"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "VIH: personas con pre-consejeria realizadas para acceso a la prueba rápida"
  coverage:
    temporal:
      start: "2010-01-01"
      end: "2014-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/vih_personas_con_pre_consejeria_realizadas_para_acceso_a_la_/datapackage.json
      sha256: 19cb1bc9dd9388b94fd01d414c3f89994ee3c810d307260d0fbb7969358ca617
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/vih_personas_con_pre_consejeria_realizadas_para_acceso_a_la_/datapackage.json
      sha256: 19cb1bc9dd9388b94fd01d414c3f89994ee3c810d307260d0fbb7969358ca617
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/vih_personas_con_pre_consejeria_realizadas_para_acceso_a_la_/datos.parquet
      sha256: 448ca63f95464eef6110f391682800523009bab98a4226ee9f42c0bbe5d3f813
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 42764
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
# VIH: personas con pre-consejeria realizadas para acceso a la prueba rápida

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2010-2014. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2010-2014 |
| Periodicidad | mensual |
| Municipios con registros | 280 |
| Desagregación | sexo |
| Filas | 12.297 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2010 | 78.057 |
| 2011 | 131.993 |
| 2012 | 182.690 |
| 2013 | 228.834 |
| 2014 | 181.949 |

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
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/vih_personas_con_pre_consejeria_realizadas_para_acceso_a_la_/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/vih_personas_con_pre_consejeria_realizadas_para_acceso_a_la_/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/vih_personas_con_pre_consejeria_realizadas_para_acceso_a_la_/datos.parquet'
where gestion = 2014 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2010-2011 | 301 | Personas con pre-consejeria realizadas para acceso a la Prueba Rápida | 1.0.4 (2013) |
| 2012 | 301 | l 22.1 Personas con pre-consejeria realizadas para acceso a la Prueba Rápida | 1.0.4 (2013) |
| 2013 | 301 | Personas con pre-consejeria realizadas para acceso a la Prueba Rápida | 1.0.4 (2013) |
| 2014 | 301 | 22.1 Personas con pre-consejeria realizadas para acceso a la Prueba Rápida | 2.0.0 (2014) |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- Algunas variables no tienen columnas de detalle con valores, sólo el total: se publica el total, sin desagregación.

[^datapackage]: Data Package de VIH: personas con pre-consejeria realizadas para acceso a la prueba rápida (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
