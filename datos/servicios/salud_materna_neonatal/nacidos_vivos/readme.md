---
type: Dataset
title: "Nacidos vivos"
description: "Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2025. Fuente: SNIS, formularios 301, 301a."
resource: "/datos/servicios/salud_materna_neonatal/nacidos_vivos/datos.parquet"
status: stable
tags:
  - "servicios"
  - "salud_materna_neonatal"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/salud_materna_neonatal/nacidos_vivos/datapackage.json"
    title: "Data Package de Nacidos vivos"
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
      es: "Nacidos vivos"
  coverage:
    temporal:
      start: "2001-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/salud_materna_neonatal/nacidos_vivos/datapackage.json
      sha256: 23ccdd3028fe90beac719f7b5d6dec2e74cf46c80385945386d56c87bebebd58
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/salud_materna_neonatal/nacidos_vivos/datapackage.json
      sha256: 23ccdd3028fe90beac719f7b5d6dec2e74cf46c80385945386d56c87bebebd58
      format: parquet
  distributions:
    - path: /datos/servicios/salud_materna_neonatal/nacidos_vivos/datos.parquet
      sha256: 2b7b9a8524e3027abf2a18a5abee79081f0651290f78e4cf042f8982f00138e7
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 167928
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
# Nacidos vivos

Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2025. Fuente: SNIS, formularios 301, 301a.[^datapackage][^snis-form-301][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2001-2025 |
| Periodicidad | mensual |
| Municipios con registros | 344 |
| Desagregación | lugar |
| Filas | 87.865 |

Valores de `lugar` (lugar):

- servicio (2001-2025)
- domicilio (2024-2025)

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2001 | 124.096 |
| 2002 | 143.045 |
| 2003 | 144.538 |
| 2004 | 148.532 |
| 2005 | 156.981 |
| 2006 | 162.511 |
| 2007 | 160.989 |
| 2008 | 164.147 |
| 2009 | 171.027 |
| 2010 | 180.796 |
| 2011 | 190.525 |
| 2012 | 189.329 |
| 2013 | 195.052 |
| 2014 | 194.777 |
| 2015 | 205.539 |
| 2016 | 200.182 |
| 2017 | 197.374 |
| 2018 | 193.796 |
| 2019 | 187.938 |
| 2020 | 168.521 |
| 2021 | 163.032 |
| 2022 | 162.242 |
| 2023 | 158.498 |
| 2024 | 153.413 |
| 2025 | 146.273 |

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
| `lugar` | string | Dónde ocurrió la atención o el evento: dentro o fuera del establecimiento; servicio o domicilio. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/salud_materna_neonatal/nacidos_vivos/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/salud_materna_neonatal/nacidos_vivos/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2001-2007 | 301 | Nacidos vivos |  |
| 2008-2013 | 301 | Nacidos vivos | 1.0.4 (2013) |
| 2014 | 301 | 11.3 Nacidos vivos | 2.0.0 (2014) |
| 2015 | 301a | Nacidos vivos | 3.0.1 (2016) |
| 2016 | 301a | Nacidos vivos | 3.0.2 (2016) |
| 2017 | 301a | Nacidos vivos | 4.0.0 (2018) |
| 2018 | 301a | Nacidos vivos | 4.0.1 (2018) |
| 2019-2020 | 301a | Nacidos vivos | 5.0.1 (2020) |
| 2021 | 301a | Nacidos vivos | 6.0.0 (2021) |
| 2022-2023 | 301a | Nacidos vivos | 6.0.1 (2022) |
| 2024-2025 | 301a | 1. Nacidos vivos | 7.0.1 (2026) |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- Algunas variables no tienen columnas de detalle con valores, sólo el total: se publica el total, sin desagregación.

[^datapackage]: Data Package de Nacidos vivos (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
