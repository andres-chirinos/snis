---
type: Dataset
title: "Dengue: viviendas positivas"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2010-2014. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/control_enfermedades/dengue_viviendas_positivas/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/dengue_viviendas_positivas/datapackage.json"
    title: "Data Package de Dengue: viviendas positivas"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Dengue: viviendas positivas"
  coverage:
    temporal:
      start: "2010-01-01"
      end: "2014-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/dengue_viviendas_positivas/datapackage.json
      sha256: 20734f0254eb942332202c1f785a7b82cec4d6531cb9e5517321a646df5942af
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/dengue_viviendas_positivas/datapackage.json
      sha256: 20734f0254eb942332202c1f785a7b82cec4d6531cb9e5517321a646df5942af
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/dengue_viviendas_positivas/datos.parquet
      sha256: 8e226fcac955c1683838e77482eec94b661a22b8d541916b3683b20e89866d06
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 5314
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
# Dengue: viviendas positivas

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2010-2014. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2010-2014 |
| Periodicidad | mensual |
| Municipios con registros | 98 |
| Desagregación |  |
| Filas | 572 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2010 | 5.177 |
| 2011 | 4.346 |
| 2012 | 6.337 |
| 2013 | 5.657 |
| 2014 | 4.793 |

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
from 'datos/servicios/control_enfermedades/dengue_viviendas_positivas/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/dengue_viviendas_positivas/datos.parquet'
where gestion = 2014 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2010-2011 | 301 | Número de viviendas positivas | 1.0.4 (2013) |
| 2012 | 301 | l 26.2 Número de viviendas positivas | 1.0.4 (2013) |
| 2013 | 301 | Número de viviendas positivas | 1.0.4 (2013) |
| 2014 | 301 | 26.2 Número de viviendas positivas | 2.0.0 (2014) |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- Algunas variables no tienen columnas de detalle con valores, sólo el total: se publica el total, sin desagregación.

[^datapackage]: Data Package de Dengue: viviendas positivas (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
