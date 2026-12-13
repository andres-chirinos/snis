---
type: Dataset
title: "Vacuna COVID-19 (2023)"
description: "Dosis aplicadas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2023. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/vacunas/covid_19_2023/datos.parquet"
status: stable
tags:
  - "servicios"
  - "vacunas"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/vacunas/covid_19_2023/datapackage.json"
    title: "Data Package de Vacuna COVID-19 (2023)"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2023.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Vacuna COVID-19 (2023)"
  coverage:
    temporal:
      start: "2023-01-01"
      end: "2023-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/vacunas/covid_19_2023/datapackage.json
      sha256: e9213d5514b99f0f443de544980034ca2b88683ba783876cc8addbc8cd31ddaa
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/vacunas/covid_19_2023/datapackage.json
      sha256: e9213d5514b99f0f443de544980034ca2b88683ba783876cc8addbc8cd31ddaa
      format: parquet
  distributions:
    - path: /datos/servicios/vacunas/covid_19_2023/datos.parquet
      sha256: 138e5976c017b6ca2d5cdb999997a1c4038c8ddcc395045bde0111f7cca75505
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 86581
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
      path: /datos/servicios/vacunas/covid_19_2021/readme.md
    - predicate: skos:related
      path: /datos/servicios/vacunas/covid_19_2022/readme.md
    - predicate: skos:related
      path: /datos/servicios/vacunas/covid_19_2024_2025/readme.md
---
# Vacuna COVID-19 (2023)

Dosis aplicadas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2023. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2023 |
| Periodicidad | mensual |
| Municipios con registros | 341 |
| Desagregación | dosis, sexo, lugar |
| Filas | 40.043 |

Valores de `dosis` (dosis):

- 1 (2023)
- 2 (2023)
- 3 (2023)
- 4 (2023)
- refuerzo (2023)
- única (2023)

Valores de `lugar` (lugar):

- dentro (2023)
- fuera (2023)

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2023 | 825.134 |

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
| `dosis` | string | Dosis: número (1 a 5), inicial, única, anual o refuerzo. |
| `sexo` | string | mujer u hombre. |
| `lugar` | string | Dónde ocurrió la atención o el evento: dentro o fuera del establecimiento; servicio o domicilio. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/vacunas/covid_19_2023/datos.parquet'
group by gestion order by gestion;

-- Por gestión y dosis
select gestion, dosis, sum(cantidad) as cantidad
from 'datos/servicios/vacunas/covid_19_2023/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/vacunas/covid_19_2023/datos.parquet'
where gestion = 2023 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Vacuna COVID-19 (2021)](../../../servicios/vacunas/covid_19_2021/readme.md): 2021, formulario 301a.
- [Vacuna COVID-19 (2022)](../../../servicios/vacunas/covid_19_2022/readme.md): 2022, formulario 301a.
- Vacuna COVID-19 (2023) (este dataset): 2023, formulario 301a.
- [Vacuna COVID-19 (2024-2025)](../../../servicios/vacunas/covid_19_2024_2025/readme.md): 2024-2025, formulario 301a.

Las categorías de `dosis` y `grupo` cambian entre estos periodos; el readme de cada uno las lista. Consultarlos juntos como una serie supone que los conjuntos de categorías de cada periodo cuentan, en total, lo mismo.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/vacunas/covid_19_2021/datos.parquet',
    'datos/servicios/vacunas/covid_19_2022/datos.parquet',
    'datos/servicios/vacunas/covid_19_2023/datos.parquet',
    'datos/servicios/vacunas/covid_19_2024_2025/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2023 | 301a | 17.23 COVID-19 1ra Dosis; 17.24 COVID-19 2da Dosis; 17.25 COVID-19 Dosis Unica; 17.26 COVID-19 3ra Dosis; 17.27 COVID-19 Dosis Anual (4ta Dosis); 17.28 COVID-19 Dosis de Refuerzo | 6.0.1 (2022) |

[^datapackage]: Data Package de Vacuna COVID-19 (2023) (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2023.aspx).
