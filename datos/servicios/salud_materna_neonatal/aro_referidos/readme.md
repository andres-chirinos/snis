---
type: Dataset
title: "ARO referidos"
description: "Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2003. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/salud_materna_neonatal/aro_referidos/datos.parquet"
status: stable
tags:
  - "servicios"
  - "salud_materna_neonatal"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/salud_materna_neonatal/aro_referidos/datapackage.json"
    title: "Data Package de ARO referidos"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2001.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "ARO referidos"
  coverage:
    temporal:
      start: "2001-01-01"
      end: "2003-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/salud_materna_neonatal/aro_referidos/datapackage.json
      sha256: da9798becfdb52dc217761aff1873c5d309a14d7afe260ec0286086c6679b309
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/salud_materna_neonatal/aro_referidos/datapackage.json
      sha256: da9798becfdb52dc217761aff1873c5d309a14d7afe260ec0286086c6679b309
      format: parquet
  distributions:
    - path: /datos/servicios/salud_materna_neonatal/aro_referidos/datos.parquet
      sha256: 2beaeda91c8cec44b2335a8d7f6bbd53c3f490be7a54d9d70456732cf62ab0c8
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 18389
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
# ARO referidos

Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2003. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2001-2003 |
| Periodicidad | mensual |
| Municipios con registros | 299 |
| Desagregación |  |
| Filas | 4.370 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2001 | 11.405 |
| 2002 | 12.253 |
| 2003 | 9.560 |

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
from 'datos/servicios/salud_materna_neonatal/aro_referidos/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/salud_materna_neonatal/aro_referidos/datos.parquet'
where gestion = 2003 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2001-2003 | 301 | ARO Referidos |  |

[^datapackage]: Data Package de ARO referidos (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2001.aspx).
