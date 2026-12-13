---
type: Dataset
title: "Cirugia maxilo faciales"
description: "Atenciones registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2005-2009. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/odontologia/cirugia_maxilo_faciales/datos.parquet"
status: stable
tags:
  - "servicios"
  - "odontologia"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/odontologia/cirugia_maxilo_faciales/datapackage.json"
    title: "Data Package de Cirugia maxilo faciales"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2009.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Cirugia maxilo faciales"
  coverage:
    temporal:
      start: "2005-01-01"
      end: "2009-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/odontologia/cirugia_maxilo_faciales/datapackage.json
      sha256: 9b6cfdc573095f24020a0fa5d9b43aa08e315aff6d0eaef6dda87d757d3bcb2a
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/odontologia/cirugia_maxilo_faciales/datapackage.json
      sha256: 9b6cfdc573095f24020a0fa5d9b43aa08e315aff6d0eaef6dda87d757d3bcb2a
      format: parquet
  distributions:
    - path: /datos/servicios/odontologia/cirugia_maxilo_faciales/datos.parquet
      sha256: 17152166f861633367ad69b497b26edd73cc08e4cd96324ca339ca38fc7a6aaf
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 7273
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
# Cirugia maxilo faciales

Atenciones registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2005-2009. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2005-2009 |
| Periodicidad | mensual |
| Municipios con registros | 129 |
| Desagregación |  |
| Filas | 1.090 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2005 | 2.304 |
| 2006 | 3.771 |
| 2007 | 3.701 |
| 2008 | 4.856 |
| 2009 | 6.577 |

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
from 'datos/servicios/odontologia/cirugia_maxilo_faciales/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/odontologia/cirugia_maxilo_faciales/datos.parquet'
where gestion = 2009 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2005-2007 | 301 | Cirugia maxilo Faciales |  |
| 2008-2009 | 301 | Cirugia maxilo faciales |  |

[^datapackage]: Data Package de Cirugia maxilo faciales (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2009.aspx).
