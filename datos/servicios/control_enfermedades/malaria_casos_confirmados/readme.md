---
type: Dataset
title: "Malaria: casos confirmados"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2007-2014. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/control_enfermedades/malaria_casos_confirmados/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/malaria_casos_confirmados/datapackage.json"
    title: "Data Package de Malaria: casos confirmados"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Malaria: casos confirmados"
  coverage:
    temporal:
      start: "2007-01-01"
      end: "2014-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/malaria_casos_confirmados/datapackage.json
      sha256: 5dee83350c382c56a503da4f96ed52da1d79b3d8aa726f50828e734eb84caa7f
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/malaria_casos_confirmados/datapackage.json
      sha256: 5dee83350c382c56a503da4f96ed52da1d79b3d8aa726f50828e734eb84caa7f
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/malaria_casos_confirmados/datos.parquet
      sha256: 97b2806408bb35d2e813902ab7910d0dde237c39a1dfeba2fad08c31ba1d8278
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 14729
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
# Malaria: casos confirmados

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2007-2014. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2007-2014 |
| Periodicidad | mensual |
| Municipios con registros | 149 |
| Desagregación | sexo, especie |
| Filas | 4.705 |

Valores de `especie` (especie):

- P. falciparum (2010-2013)
- P. vivax (2010-2013)

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2007 | 13.862 |
| 2008 | 9.267 |
| 2009 | 9.061 |
| 2010 | 11.699 |
| 2011 | 5.823 |
| 2012 | 4.059 |
| 2013 | 3.784 |
| 2014 | 3.417 |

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
| `especie` | string | Especie de Plasmodium. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/malaria_casos_confirmados/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/malaria_casos_confirmados/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/malaria_casos_confirmados/datos.parquet'
where gestion = 2014 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2007 | 301 | Total de casos confirmados |  |
| 2008-2011 | 301 | Total de casos confirmados | 1.0.4 (2013) |
| 2012 | 301 | l 21.2 Total de casos confirmados | 1.0.4 (2013) |
| 2013 | 301 | Total de casos confirmados | 1.0.4 (2013) |
| 2014 | 301 | 21.2 Total de casos confirmados | 2.0.0 (2014) |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- Algunas variables no tienen columnas de detalle con valores, sólo el total: se publica el total, sin desagregación.

[^datapackage]: Data Package de Malaria: casos confirmados (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
