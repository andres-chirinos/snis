---
type: Dataset
title: "CAI de sector realizados"
description: "Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2004-2009. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/gestion_comunidad/cai_de_sector_realizados/datos.parquet"
status: stable
tags:
  - "servicios"
  - "gestion_comunidad"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/gestion_comunidad/cai_de_sector_realizados/datapackage.json"
    title: "Data Package de CAI de sector realizados"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2009.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "CAI de sector realizados"
  coverage:
    temporal:
      start: "2004-01-01"
      end: "2009-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/gestion_comunidad/cai_de_sector_realizados/datapackage.json
      sha256: 754ca91f712ba39bf8be8479f8ac3d329c5c8b5c3fcf92311e437553a9fd1187
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/gestion_comunidad/cai_de_sector_realizados/datapackage.json
      sha256: 754ca91f712ba39bf8be8479f8ac3d329c5c8b5c3fcf92311e437553a9fd1187
      format: parquet
  distributions:
    - path: /datos/servicios/gestion_comunidad/cai_de_sector_realizados/datos.parquet
      sha256: 58e7f35a05b7aebe08124c3090c8053aac31eba7f9e13e82324be5f28d4525b6
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 32572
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
      path: /datos/servicios/gestion_comunidad/cai_de_establecimiento/readme.md
---
# CAI de sector realizados

Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2004-2009. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2004-2009 |
| Periodicidad | mensual |
| Municipios con registros | 325 |
| Desagregación |  |
| Filas | 11.500 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2004 | 6.085 |
| 2005 | 5.968 |
| 2006 | 6.390 |
| 2007 | 6.112 |
| 2008 | 6.388 |
| 2009 | 6.063 |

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
from 'datos/servicios/gestion_comunidad/cai_de_sector_realizados/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/gestion_comunidad/cai_de_sector_realizados/datos.parquet'
where gestion = 2009 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- CAI de sector realizados (este dataset): 2004-2009, formulario 301.
- [CAI de establecimiento](../../../servicios/gestion_comunidad/cai_de_establecimiento/readme.md): 2010-2025, formulario 301, 301a.

Hasta 2009 la variable es "CAI de sector realizados"; desde 2010, "CAI de establecimiento". Consultarlos juntos como una serie supone que las dos cuentan lo mismo.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/gestion_comunidad/cai_de_sector_realizados/datos.parquet',
    'datos/servicios/gestion_comunidad/cai_de_establecimiento/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2004-2007 | 301 | Nº de CAI de sector realizados |  |
| 2008-2009 | 301 | Nº de CAI de sector realizados | 1.0.4 (2013) |

[^datapackage]: Data Package de CAI de sector realizados (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2009.aspx).
