---
type: Dataset
title: "Hemorragia de la primera mitad del embarazo (2015-2023)"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2015-2023. Fuente: SNIS, formularios 302a."
resource: "/datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2015_2023/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "salud materna"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2015_2023/datapackage.json"
    title: "Data Package de Hemorragia de la primera mitad del embarazo (2015-2023)"
  - id: "snis-form-302a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2023_302a.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Hemorragia de la primera mitad del embarazo (2015-2023)"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2023-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2015_2023/datapackage.json
      sha256: 43f29889af0891389dad1430da393cb726bb43d9934048d1cb848fd72dc17dc6
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2015_2023/datapackage.json
      sha256: 43f29889af0891389dad1430da393cb726bb43d9934048d1cb848fd72dc17dc6
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2015_2023/datos.parquet
      sha256: e8e85e0df375a4171f8fa647dea38a8ea4947c0f4cdeaabfd648d9bb7c7bd637
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 71024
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
      path: /datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2010_2014/readme.md
    - predicate: skos:related
      path: /datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2024_2025/readme.md
---
# Hemorragia de la primera mitad del embarazo (2015-2023)

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2015-2023. Fuente: SNIS, formularios 302a.[^datapackage][^snis-form-302a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2023 |
| Periodicidad | semanal |
| Municipios con registros | 321 |
| Desagregación | desenlace, sexo |
| Filas | 26.595 |

Valores de `desenlace` (desenlace):

- no especificado (2015-2023)

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2015 | 20.426 |
| 2016 | 20.941 |
| 2017 | 23.094 |
| 2018 | 22.693 |
| 2019 | 20.048 |
| 2020 | 15.225 |
| 2021 | 18.709 |
| 2022 | 17.923 |
| 2023 | 19.761 |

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
from 'datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2015_2023/datos.parquet'
group by gestion order by gestion;

-- Por gestión y desenlace
select gestion, desenlace, sum(casos) as casos
from 'datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2015_2023/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/hemorragia_primera_mitad_embarazo_2015_2023/datos.parquet'
where gestion = 2023 group by all order by casos desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Hemorragia de la primera mitad del embarazo (2001-2009)](../../../vigilancia/casos/hemorragia_primera_mitad_embarazo_2001_2009/readme.md): 2001-2009, formulario 302.
- [Hemorragia de la primera mitad del embarazo (2010-2014)](../../../vigilancia/casos/hemorragia_primera_mitad_embarazo_2010_2014/readme.md): 2010-2014, formulario 302.
- Hemorragia de la primera mitad del embarazo (2015-2023) (este dataset): 2015-2023, formulario 302a.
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
| 2015 | 302a | Hemorragia de la primera mitad del embarazo (< 22 sem) aborto | 3.0.1 (2016) |
| 2016 | 302a | Hemorragia de la primera mitad del embarazo (< 22 sem) aborto | 3.0.2 (2016) |
| 2017 | 302a | Hemorragia de la primera mitad del embarazo (< 22 sem) aborto | 4.0.0 (2018) |
| 2018 | 302a | Hemorragia de la primera mitad del embarazo (< 22 sem) aborto | 4.0.1 (2018) |
| 2019-2020 | 302a | Hemorragia de la primera mitad del embarazo (< 22 sem) aborto | 5.0.1 (2020) |
| 2021 | 302a | Hemorragia de la primera mitad del embarazo (< 22 sem) aborto | 6.0.0 (2021) |
| 2022-2023 | 302a | Hemorragia de la primera mitad del embarazo (< 22 sem) aborto | 6.0.1 (2022) |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- Algunas variables no tienen columnas de detalle con valores, sólo el total: se publica el total, sin desagregación.

[^datapackage]: Data Package de Hemorragia de la primera mitad del embarazo (2015-2023) (`datapackage.json`).
[^snis-form-302a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2023_302a.aspx).
