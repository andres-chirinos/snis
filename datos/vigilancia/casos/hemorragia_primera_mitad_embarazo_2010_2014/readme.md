---
type: Dataset
title: "Hemorragia de la primera mitad del embarazo (2010-2014)"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2010-2014. Fuente: SNIS, formularios 302."
resource: "/datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2010_2014/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "salud materna"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2010_2014/datapackage.json"
    title: "Data Package de Hemorragia de la primera mitad del embarazo (2010-2014)"
  - id: "snis-form-302"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Hemorragia de la primera mitad del embarazo (2010-2014)"
  coverage:
    temporal:
      start: "2010-01-01"
      end: "2014-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2010_2014/datapackage.json
      sha256: 4e54237b8bad4167420f6da64f956def6841e7044e80f598747d8e28a647a0fd
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2010_2014/datapackage.json
      sha256: 4e54237b8bad4167420f6da64f956def6841e7044e80f598747d8e28a647a0fd
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2010_2014/datos.parquet
      sha256: 8199fb97b1930e8d930341c2ade062a5a86b4d7413e0dcd9af6e86383b47da7d
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 72768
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
      path: /datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2001_2009/readme.md
    - predicate: skos:related
      path: /datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2015_2023/readme.md
    - predicate: skos:related
      path: /datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2024_2025/readme.md
---
# Hemorragia de la primera mitad del embarazo (2010-2014)

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2010-2014. Fuente: SNIS, formularios 302.[^datapackage][^snis-form-302]

## Qué es

| | |
| --- | --- |
| Gestiones | 2010-2014 |
| Periodicidad | semanal |
| Municipios con registros | 320 |
| Desagregación | desenlace, sexo |
| Filas | 26.192 |

Valores de `desenlace` (desenlace):

- no especificado (2010-2014)
- terminó en aborto (2010-2014)

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2010 | 32.232 |
| 2011 | 32.947 |
| 2012 | 35.236 |
| 2013 | 39.746 |
| 2014 | 34.524 |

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
from 'datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2010_2014/datos.parquet'
group by gestion order by gestion;

-- Por gestión y desenlace
select gestion, desenlace, sum(casos) as casos
from 'datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2010_2014/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2010_2014/datos.parquet'
where gestion = 2014 group by all order by casos desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Hemorragia de la primera mitad del embarazo (2001-2009)](../../../vigilancia/casos/hemorragia_primera_mitad_embarazo_2001_2009/readme.md): 2001-2009, formulario 302.
- Hemorragia de la primera mitad del embarazo (2010-2014) (este dataset): 2010-2014, formulario 302.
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
| 2010-2013 | 302 | Hemorragia de la primera mitad del embarazo (<22 | 1.0.4 (2013) |
| 2014 | 302 | Hemorragia de la primera mitad del embarazo (<22 | 2.0.0 (2014) |

[^datapackage]: Data Package de Hemorragia de la primera mitad del embarazo (2010-2014) (`datapackage.json`).
[^snis-form-302]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302 (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2014_2.aspx).
