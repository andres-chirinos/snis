---
type: Dataset
title: "Mujeres que recibieron orientación en anticoncepción"
description: "Atenciones registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2021-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/anticoncepcion_prevencion_cancer/mujeres_que_recibieron_orientacion_en_anticoncepcion/datos.parquet"
status: stable
tags:
  - "servicios"
  - "anticoncepcion_prevencion_cancer"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/anticoncepcion_prevencion_cancer/mujeres_que_recibieron_orientacion_en_anticoncepcion/datapackage.json"
    title: "Data Package de Mujeres que recibieron orientación en anticoncepción"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Mujeres que recibieron orientación en anticoncepción"
  coverage:
    temporal:
      start: "2021-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/anticoncepcion_prevencion_cancer/mujeres_que_recibieron_orientacion_en_anticoncepcion/datapackage.json
      sha256: 723ff75883c3e2a67cd3baefe0bb12cdbc9f66ffc60d0d79d3af77aba429766c
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/anticoncepcion_prevencion_cancer/mujeres_que_recibieron_orientacion_en_anticoncepcion/datapackage.json
      sha256: 723ff75883c3e2a67cd3baefe0bb12cdbc9f66ffc60d0d79d3af77aba429766c
      format: parquet
  distributions:
    - path: /datos/servicios/anticoncepcion_prevencion_cancer/mujeres_que_recibieron_orientacion_en_anticoncepcion/datos.parquet
      sha256: d2604bf60a367406a5a574d95ced26a7ad1d206c08965c4623f09a231f66424c
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 213909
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
      path: /datos/servicios/anticoncepcion_prevencion_cancer/personas_que_recibieron_orientacion_en_anticoncepcion/readme.md
    - predicate: skos:related
      path: /datos/servicios/anticoncepcion_prevencion_cancer/varones_que_recibieron_orientacion_en_anticoncepcion/readme.md
---
# Mujeres que recibieron orientación en anticoncepción

Atenciones registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2021-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2021-2025 |
| Periodicidad | mensual |
| Municipios con registros | 343 |
| Desagregación | edad |
| Filas | 68.253 |

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2021-2023 | <15, 15-19, 20-34, 35-49, 50+ |
| 2024-2025 | <10, 10-14, 15-19, 20-34, 35-49, 50+ |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2021 | 363.384 |
| 2022 | 486.333 |
| 2023 | 522.955 |
| 2024 | 506.799 |
| 2025 | 472.851 |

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
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/anticoncepcion_prevencion_cancer/mujeres_que_recibieron_orientacion_en_anticoncepcion/datos.parquet'
group by gestion order by gestion;

-- Por gestión y edad_grupo
select gestion, edad_grupo, sum(cantidad) as cantidad
from 'datos/servicios/anticoncepcion_prevencion_cancer/mujeres_que_recibieron_orientacion_en_anticoncepcion/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/anticoncepcion_prevencion_cancer/mujeres_que_recibieron_orientacion_en_anticoncepcion/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Personas que recibieron orientación en anticoncepción](../../../servicios/anticoncepcion_prevencion_cancer/personas_que_recibieron_orientacion_en_anticoncepcion/readme.md): 2001-2020, formulario 301, 301a.
- Mujeres que recibieron orientación en anticoncepción (este dataset): 2021-2025, formulario 301a.
- [Varones que recibieron orientación en anticoncepción](../../../servicios/anticoncepcion_prevencion_cancer/varones_que_recibieron_orientacion_en_anticoncepcion/readme.md): 2021-2025, formulario 301a.

Hasta 2020 el formulario cuenta personas que recibieron orientación en anticoncepción; desde 2021, mujeres y varones por separado. Consultarlos juntos como una serie supone que mujeres y varones suman lo mismo que "personas".

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/anticoncepcion_prevencion_cancer/personas_que_recibieron_orientacion_en_anticoncepcion/datos.parquet',
    'datos/servicios/anticoncepcion_prevencion_cancer/mujeres_que_recibieron_orientacion_en_anticoncepcion/datos.parquet',
    'datos/servicios/anticoncepcion_prevencion_cancer/varones_que_recibieron_orientacion_en_anticoncepcion/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2021 | 301a | Número de mujeres que recibieron orientación en Anticoncepción | 6.0.0 (2021) |
| 2022-2023 | 301a | Número de mujeres que recibieron orientación en Anticoncepción | 6.0.1 (2022) |
| 2024-2025 | 301a | Número de mujeres que recibieron orientación en Anticoncepción | 7.0.1 (2026) |

[^datapackage]: Data Package de Mujeres que recibieron orientación en anticoncepción (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
