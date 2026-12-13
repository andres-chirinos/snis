---
type: Dataset
title: "Vacuna SRP (sarampión, rubéola y parotiditis) (2001-2009)"
description: "Dosis aplicadas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2009. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/vacunas/srp_2001_2009/datos.parquet"
status: stable
tags:
  - "servicios"
  - "vacunas"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/vacunas/srp_2001_2009/datapackage.json"
    title: "Data Package de Vacuna SRP (sarampión, rubéola y parotiditis) (2001-2009)"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2009.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Vacuna SRP (sarampión, rubéola y parotiditis) (2001-2009)"
  coverage:
    temporal:
      start: "2001-01-01"
      end: "2009-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/vacunas/srp_2001_2009/datapackage.json
      sha256: f79ea12a20b274acd97ca6455991eb1352dbca493fcbe4ad224d97b56638b455
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/vacunas/srp_2001_2009/datapackage.json
      sha256: f79ea12a20b274acd97ca6455991eb1352dbca493fcbe4ad224d97b56638b455
      format: parquet
  distributions:
    - path: /datos/servicios/vacunas/srp_2001_2009/datos.parquet
      sha256: 3b17d0595f340f402beda6d5c4525434267f99b2724b69337e67b313c79efd81
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 119782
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
    - predicate: skos:related
      path: /datos/servicios/vacunas/srp_2010_2017/readme.md
    - predicate: skos:related
      path: /datos/servicios/vacunas/srp_2018_2025/readme.md
---
# Vacuna SRP (sarampión, rubéola y parotiditis) (2001-2009)

Dosis aplicadas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2009. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2001-2009 |
| Periodicidad | mensual |
| Municipios con registros | 325 |
| Desagregación | edad, lugar |
| Filas | 57.795 |

Valores de `lugar` (lugar):

- dentro (2001-2009)
- fuera (2001-2009)

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2001-2009 | 1 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2001 | 262.306 |
| 2002 | 238.267 |
| 2003 | 262.507 |
| 2004 | 230.942 |
| 2005 | 230.125 |
| 2006 | 228.828 |
| 2007 | 216.064 |
| 2008 | 226.318 |
| 2009 | 225.037 |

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
| `edad_desde` | number | Edad mínima de la banda, en años (6 meses = 0,5). |
| `edad_hasta` | number | Edad máxima de la banda, en años, sin incluir. Vacía si la banda no tiene límite. |
| `edad_grupo` | string | Banda de edad en texto corto: "<6m" (menos de 6 meses), "1-4", "60+". |
| `lugar` | string | Dónde ocurrió la atención o el evento: dentro o fuera del establecimiento; servicio o domicilio. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/vacunas/srp_2001_2009/datos.parquet'
group by gestion order by gestion;

-- Por gestión y edad_grupo
select gestion, edad_grupo, sum(cantidad) as cantidad
from 'datos/servicios/vacunas/srp_2001_2009/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/vacunas/srp_2001_2009/datos.parquet'
where gestion = 2009 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- Vacuna SRP (sarampión, rubéola y parotiditis) (2001-2009) (este dataset): 2001-2009, formulario 301.
- [Vacuna SRP (sarampión, rubéola y parotiditis) (2010-2017)](../../../servicios/vacunas/srp_2010_2017/readme.md): 2010-2017, formulario 301, 301a.
- [Vacuna SRP (sarampión, rubéola y parotiditis) (2018-2025)](../../../servicios/vacunas/srp_2018_2025/readme.md): 2018-2025, formulario 301a.

Las categorías de `dosis` cambian entre estos periodos; el readme de cada uno las lista. Consultarlos juntos como una serie supone que los conjuntos de categorías de cada periodo cuentan, en total, lo mismo.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/vacunas/srp_2001_2009/datos.parquet',
    'datos/servicios/vacunas/srp_2010_2017/datos.parquet',
    'datos/servicios/vacunas/srp_2018_2025/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2001-2007 | 301 | Vacunaciones SRP dentro de servicio; Vacunaciones SRP fuera de servicio |  |
| 2008-2009 | 301 | Vacunaciones SRP |  |

[^datapackage]: Data Package de Vacuna SRP (sarampión, rubéola y parotiditis) (2001-2009) (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2009.aspx).
