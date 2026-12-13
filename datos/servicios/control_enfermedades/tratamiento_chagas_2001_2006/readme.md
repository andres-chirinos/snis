---
type: Dataset
title: "Tratamientos de chagas (2001-2006)"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2006. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/control_enfermedades/tratamiento_chagas_2001_2006/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/tratamiento_chagas_2001_2006/datapackage.json"
    title: "Data Package de Tratamientos de chagas (2001-2006)"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2007.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Tratamientos de chagas (2001-2006)"
  coverage:
    temporal:
      start: "2001-01-01"
      end: "2006-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/tratamiento_chagas_2001_2006/datapackage.json
      sha256: 77faa8e302cc0d5063a85c5b1c174feb1d3bb93e6c4d0cdae919bbbb52212373
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/tratamiento_chagas_2001_2006/datapackage.json
      sha256: 77faa8e302cc0d5063a85c5b1c174feb1d3bb93e6c4d0cdae919bbbb52212373
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/tratamiento_chagas_2001_2006/datos.parquet
      sha256: 9d0f1af463a123a36c4cb5d9b85c41a127e06b8ac5611a70020e3184cf2dc8b2
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 4192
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
      path: /datos/servicios/control_enfermedades/tratamiento_chagas_2008_2009/readme.md
    - predicate: skos:related
      path: /datos/servicios/control_enfermedades/tratamiento_chagas_2010_2025/readme.md
---
# Tratamientos de chagas (2001-2006)

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2006. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2001-2006 |
| Periodicidad | mensual |
| Municipios con registros | 66 |
| Desagregación | edad, tratamiento iniciado o concluido |
| Filas | 187 |

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2001-2003 | <5 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2001 | 3.323 |
| 2002 | 738 |
| 2003 | 202 |
| 2004 | 74 |
| 2005 | 180 |
| 2006 | 615 |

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
| `tratamiento` | string | Estado del tratamiento: iniciado o concluido. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/tratamiento_chagas_2001_2006/datos.parquet'
group by gestion order by gestion;

-- Por gestión y edad_grupo
select gestion, edad_grupo, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/tratamiento_chagas_2001_2006/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/tratamiento_chagas_2001_2006/datos.parquet'
where gestion = 2006 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- Tratamientos de chagas (2001-2006) (este dataset): 2001-2006, formulario 301.
- [Tratamientos de chagas (2008-2009)](../../../servicios/control_enfermedades/tratamiento_chagas_2008_2009/readme.md): 2008-2009, formulario 301.
- [Tratamientos de chagas (2010-2025)](../../../servicios/control_enfermedades/tratamiento_chagas_2010_2025/readme.md): 2010-2025, formulario 301, 301a.

Las categorías de `tratamiento` cambian entre estos periodos; el readme de cada uno las lista. Consultarlos juntos como una serie supone que los conjuntos de categorías de cada periodo cuentan, en total, lo mismo.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/control_enfermedades/tratamiento_chagas_2001_2006/datos.parquet',
    'datos/servicios/control_enfermedades/tratamiento_chagas_2008_2009/datos.parquet',
    'datos/servicios/control_enfermedades/tratamiento_chagas_2010_2025/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2001-2003 | 301 | Tratamientos iniciados en el mes a niños <5 a |  |
| 2004 | 301 | Tratamientos iniciados en el mes a niños menores |  |
| 2005-2006 | 301 | Tratamientos iniciados en el mes a niños meno |  |

[^datapackage]: Data Package de Tratamientos de chagas (2001-2006) (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2007.aspx).
