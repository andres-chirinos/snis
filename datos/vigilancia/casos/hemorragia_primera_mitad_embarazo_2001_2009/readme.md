---
type: Dataset
title: "Hemorragia de la primera mitad del embarazo (2001-2009)"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2001-2003, 2005-2009. Fuente: SNIS, formularios 302."
resource: "/datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2001_2009/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "salud materna"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2001_2009/datapackage.json"
    title: "Data Package de Hemorragia de la primera mitad del embarazo (2001-2009)"
  - id: "snis-form-302"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2009.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Hemorragia de la primera mitad del embarazo (2001-2009)"
  coverage:
    temporal:
      start: "2001-01-01"
      end: "2009-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2001_2009/datapackage.json
      sha256: 070a73acd903325243e6686b4ca3520a72936d7a70229e68b1c94a1be451ebd1
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2001_2009/datapackage.json
      sha256: 070a73acd903325243e6686b4ca3520a72936d7a70229e68b1c94a1be451ebd1
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2001_2009/datos.parquet
      sha256: 1173722e144399ce1becfcf2a7509d24f8e1d38aa4bb4b6d4bb652bb971143d4
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 69739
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
      path: /datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2010_2014/readme.md
    - predicate: skos:related
      path: /datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2015_2023/readme.md
    - predicate: skos:related
      path: /datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2024_2025/readme.md
---
# Hemorragia de la primera mitad del embarazo (2001-2009)

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2001-2003, 2005-2009. Fuente: SNIS, formularios 302.[^datapackage][^snis-form-302]

## Qué es

| | |
| --- | --- |
| Gestiones | 2001-2003, 2005-2009 |
| Periodicidad | semanal |
| Municipios con registros | 314 |
| Desagregación | desenlace, sexo |
| Filas | 23.567 |

Valores de `desenlace` (desenlace):

- no especificado (2001-2003, 2005-2009)

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2001 | 14.196 |
| 2002 | 14.091 |
| 2003 | 12.696 |
| 2005 | 15.100 |
| 2006 | 14.920 |
| 2007 | 16.870 |
| 2008 | 20.275 |
| 2009 | 21.905 |

## Cómo utilizar

Cada fila da el número de casos de un periodo, un municipio y una población. Para obtener un total, sume las filas: el dataset no tiene filas de total. Una combinación sin fila significa que no hubo registros. Las convenciones de tiempo, territorio y población están en el [catálogo](../../../README.md#cómo-leer-los-datos).

| Columna | Tipo | Descripción |
| --- | --- | --- |
| `gestion` | integer | Año calendario (gestión) del registro. |
| `semana` | integer | Semana epidemiológica, de 1 a 53. Va de domingo a sábado. |
| `fecha_inicio` | date | Primer día de la semana o del mes. |
| `departamento` | string | Nombre del departamento. |
| `municipio` | string | Nombre del municipio. |
| `municipio_codigo` | string | Código del municipio, 6 dígitos: departamento (2), provincia (2) y municipio (2). |
| `desenlace` | string | Desenlace. |
| `sexo` | string | mujer u hombre. |
| `casos` | integer | Número de casos en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(casos) as casos
from 'datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2001_2009/datos.parquet'
group by gestion order by gestion;

-- Por gestión y desenlace
select gestion, desenlace, sum(casos) as casos
from 'datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2001_2009/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2001_2009/datos.parquet'
where gestion = 2009 group by all order by casos desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- Hemorragia de la primera mitad del embarazo (2001-2009) (este dataset): 2001-2009, formulario 302.
- [Hemorragia de la primera mitad del embarazo (2010-2014)](../../../vigilancia/casos/hemorragia_primera_mitad_embarazo_2010_2014/readme.md): 2010-2014, formulario 302.
- [Hemorragia de la primera mitad del embarazo (2015-2023)](../../../vigilancia/casos/hemorragia_primera_mitad_embarazo_2015_2023/readme.md): 2015-2023, formulario 302a.
- [Hemorragia de la primera mitad del embarazo (2024-2025)](../../../vigilancia/casos/hemorragia_primera_mitad_embarazo_2024_2025/readme.md): 2024-2025, formulario 302a.

Las categorías de `desenlace` cambian entre estos periodos; el readme de cada uno las lista. Consultarlos juntos como una serie supone que los conjuntos de categorías de cada periodo cuentan, en total, lo mismo. En 2024 las dos partes suman lo mismo que la variable única de 2023 (20.570 y 19.761). En 2010-2014 suman unos 32 mil, más que la variable única de 2009 (21.905) y de 2015 (20.426): pueden superponerse.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(casos) as casos
from read_parquet([
    'datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2001_2009/datos.parquet',
    'datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2010_2014/datos.parquet',
    'datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2015_2023/datos.parquet',
    'datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2024_2025/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2001-2003 | 302 | 77.- Hemorragia de la primera mitad del embarazo |  |
| 2005-2007 | 302 | 45 Hemorragia de la primera mitad del embarazo (<22 sem) | 1.0.4 (2013) |
| 2008-2009 | 302 | 44 Hemorragia de la primera mitad del embarazo (<22 sem) | 1.0.4 (2013) |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- Algunas variables no tienen columnas de detalle con valores, sólo el total: se publica el total, sin desagregación.

[^datapackage]: Data Package de Hemorragia de la primera mitad del embarazo (2001-2009) (`datapackage.json`).
[^snis-form-302]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302 (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2009.aspx).
