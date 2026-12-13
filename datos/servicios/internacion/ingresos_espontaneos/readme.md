---
type: Dataset
title: "Ingresos espontáneos"
description: "Registros de internación en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2025. Fuente: SNIS, formularios 301, 301a."
resource: "/datos/servicios/internacion/ingresos_espontaneos/datos.parquet"
status: stable
tags:
  - "servicios"
  - "internacion"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/internacion/ingresos_espontaneos/datapackage.json"
    title: "Data Package de Ingresos espontáneos"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Ingresos espontáneos"
  coverage:
    temporal:
      start: "2001-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/internacion/ingresos_espontaneos/datapackage.json
      sha256: b1a6670e19187552882bb7af39d457fbe0fffba681f666c6e3bc69031d0ca717
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/internacion/ingresos_espontaneos/datapackage.json
      sha256: b1a6670e19187552882bb7af39d457fbe0fffba681f666c6e3bc69031d0ca717
      format: parquet
  distributions:
    - path: /datos/servicios/internacion/ingresos_espontaneos/datos.parquet
      sha256: 41b9a52d3c34ae5205d7ce3080198b6b27a02f3656fc5440321bfab7154ead0e
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 230990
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
# Ingresos espontáneos

Registros de internación en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2025. Fuente: SNIS, formularios 301, 301a.[^datapackage][^snis-form-301][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2001-2025 |
| Periodicidad | mensual |
| Municipios con registros | 343 |
| Desagregación | sexo |
| Filas | 108.834 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2001 | 311.799 |
| 2002 | 408.856 |
| 2003 | 437.410 |
| 2004 | 475.836 |
| 2005 | 502.020 |
| 2006 | 533.776 |
| 2007 | 542.688 |
| 2008 | 583.366 |
| 2009 | 622.873 |
| 2010 | 626.292 |
| 2011 | 678.308 |
| 2012 | 672.855 |
| 2013 | 687.697 |
| 2014 | 706.849 |
| 2015 | 678.532 |
| 2016 | 669.840 |
| 2017 | 655.079 |
| 2018 | 653.176 |
| 2019 | 625.897 |
| 2020 | 483.868 |
| 2021 | 529.995 |
| 2022 | 579.298 |
| 2023 | 671.364 |
| 2024 | 678.348 |
| 2025 | 703.373 |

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
from 'datos/servicios/internacion/ingresos_espontaneos/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/internacion/ingresos_espontaneos/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/internacion/ingresos_espontaneos/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2001-2007 | 301 | Ingresos espontáneos |  |
| 2008-2013 | 301 | Ingresos espontáneos | 1.0.4 (2013) |
| 2014 | 301 | 13. 2 Ingresos espontáneos | 2.0.0 (2014) |
| 2015 | 301a | Ingresos espontáneos | 3.0.1 (2016) |
| 2016 | 301a | Ingresos espontáneos | 3.0.2 (2016) |
| 2017 | 301a | Ingresos espontáneos | 4.0.0 (2018) |
| 2018 | 301a | Ingresos espontáneos | 4.0.1 (2018) |
| 2019-2020 | 301a | Ingresos espontáneos | 5.0.1 (2020) |
| 2021 | 301a | Ingresos espontáneos | 6.0.0 (2021) |
| 2022-2023 | 301a | Ingresos espontáneos | 6.0.1 (2022) |
| 2024-2025 | 301a | Ingresos espontáneos | 7.0.1 (2026) |

[^datapackage]: Data Package de Ingresos espontáneos (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
