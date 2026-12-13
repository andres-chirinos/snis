---
type: Dataset
title: "RPS, parteras y promotores activos"
description: "Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2003. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/gestion_comunidad/rps_parteras_y_promotores_activos/datos.parquet"
status: stable
tags:
  - "servicios"
  - "gestion_comunidad"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/gestion_comunidad/rps_parteras_y_promotores_activos/datapackage.json"
    title: "Data Package de RPS, parteras y promotores activos"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2001.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "RPS, parteras y promotores activos"
  coverage:
    temporal:
      start: "2001-01-01"
      end: "2003-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/gestion_comunidad/rps_parteras_y_promotores_activos/datapackage.json
      sha256: bc803bfe60aea627251ec8b0ccde45753f38b91148b0f511247203a9c42b987a
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/gestion_comunidad/rps_parteras_y_promotores_activos/datapackage.json
      sha256: bc803bfe60aea627251ec8b0ccde45753f38b91148b0f511247203a9c42b987a
      format: parquet
  distributions:
    - path: /datos/servicios/gestion_comunidad/rps_parteras_y_promotores_activos/datos.parquet
      sha256: 8d3e231d79a6b9cda4f121118b4c29b1fab14dddf14e6590cb7d0dff7c3a5369
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 22398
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
# RPS, parteras y promotores activos

Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2003. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2001-2003 |
| Periodicidad | mensual |
| Municipios con registros | 306 |
| Desagregación |  |
| Filas | 7.992 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2001 | 56.179 |
| 2002 | 53.052 |
| 2003 | 38.664 |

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
from 'datos/servicios/gestion_comunidad/rps_parteras_y_promotores_activos/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/gestion_comunidad/rps_parteras_y_promotores_activos/datos.parquet'
where gestion = 2003 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2001-2003 | 301 | Nº de RPS, Parteras y promotores Activos |  |

[^datapackage]: Data Package de RPS, parteras y promotores activos (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2001.aspx).
