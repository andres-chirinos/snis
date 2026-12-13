---
type: Dataset
title: "Tratamientos iniciados de tuberculosis y lepra (2001-2009)"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2009. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2001_2009/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2001_2009/datapackage.json"
    title: "Data Package de Tratamientos iniciados de tuberculosis y lepra (2001-2009)"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2009.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Tratamientos iniciados de tuberculosis y lepra (2001-2009)"
  coverage:
    temporal:
      start: "2001-01-01"
      end: "2009-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2001_2009/datapackage.json
      sha256: e350ae3a40059fda0e063ef5b98bd7d71aac02bf69c11cf5657abc5dbc76c8d7
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2001_2009/datapackage.json
      sha256: e350ae3a40059fda0e063ef5b98bd7d71aac02bf69c11cf5657abc5dbc76c8d7
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2001_2009/datos.parquet
      sha256: d635d1bd7b2e43778d4c97d3ce6f7ab2b592f7c2c393001901eea4616bf1b1b4
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 54622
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
    - predicate: skos:related
      path: /datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2010_2023/readme.md
    - predicate: skos:related
      path: /datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2024_2025/readme.md
---
# Tratamientos iniciados de tuberculosis y lepra (2001-2009)

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2009. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2001-2009 |
| Periodicidad | mensual |
| Municipios con registros | 316 |
| Desagregación | esquema |
| Filas | 19.199 |

Valores de `esquema` (esquema):

- I (2001-2009)
- II (2001-2009)
- III (2001-2009)

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2001 | 10.868 |
| 2002 | 11.402 |
| 2003 | 10.347 |
| 2004 | 9.379 |
| 2005 | 8.856 |
| 2006 | 8.466 |
| 2007 | 8.752 |
| 2008 | 8.698 |
| 2009 | 8.879 |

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
| `esquema` | string | Esquema de tratamiento. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2001_2009/datos.parquet'
group by gestion order by gestion;

-- Por gestión y esquema
select gestion, esquema, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2001_2009/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2001_2009/datos.parquet'
where gestion = 2009 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- Tratamientos iniciados de tuberculosis y lepra (2001-2009) (este dataset): 2001-2009, formulario 301.
- [Tratamientos iniciados de tuberculosis y lepra (2010-2023)](../../../servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2010_2023/readme.md): 2010-2023, formulario 301, 301a.
- [Tratamientos iniciados de tuberculosis y lepra (2024-2025)](../../../servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2024_2025/readme.md): 2024-2025, formulario 301a.

Las categorías de `esquema` cambian entre estos periodos; el readme de cada uno las lista. Consultarlos juntos como una serie supone que los conjuntos de categorías de cada periodo cuentan, en total, lo mismo.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2001_2009/datos.parquet',
    'datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2010_2023/datos.parquet',
    'datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2024_2025/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2001-2007 | 301 | Tratamientos iniciados con esquema l; Tratamientos iniciados con esquema ll; Tratamientos iniciados con esquema lll |  |
| 2008-2009 | 301 | Tratamientos iniciados con esquema l; Tratamientos iniciados con esquema ll; Tratamientos iniciados con esquema lll | 1.0.4 (2013) |

[^datapackage]: Data Package de Tratamientos iniciados de tuberculosis y lepra (2001-2009) (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2009.aspx).
