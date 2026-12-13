---
type: Dataset
title: "Sesiones de fisioterapia realizadas en internación"
description: "Estudios y procedimientos realizados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 301b."
resource: "/datos/servicios/diagnostico_tratamiento/sesiones_de_fisioterapia_realizadas_en_internacion/datos.parquet"
status: stable
tags:
  - "servicios"
  - "diagnostico_tratamiento"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/diagnostico_tratamiento/sesiones_de_fisioterapia_realizadas_en_internacion/datapackage.json"
    title: "Data Package de Sesiones de fisioterapia realizadas en internación"
  - id: "snis-form-301b"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301b_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301b"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Sesiones de fisioterapia realizadas en internación"
  coverage:
    temporal:
      start: "2024-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/diagnostico_tratamiento/sesiones_de_fisioterapia_realizadas_en_internacion/datapackage.json
      sha256: 7580a0b34488f4aa6f4e23aa992d228f7ab1e0d0fab2a05cac17852b8ab0415b
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/diagnostico_tratamiento/sesiones_de_fisioterapia_realizadas_en_internacion/datapackage.json
      sha256: 7580a0b34488f4aa6f4e23aa992d228f7ab1e0d0fab2a05cac17852b8ab0415b
      format: parquet
  distributions:
    - path: /datos/servicios/diagnostico_tratamiento/sesiones_de_fisioterapia_realizadas_en_internacion/datos.parquet
      sha256: fa00aa224685040112ac3d84d90d9e185ae74d0eb21541aebddd02024f2878e3
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 6901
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
      path: /datos/servicios/diagnostico_tratamiento/sesiones_de_fisioterapia_realizadas/readme.md
    - predicate: skos:related
      path: /datos/servicios/diagnostico_tratamiento/seciones_de_fisioterapia_realizadas_en_c_e/readme.md
---
# Sesiones de fisioterapia realizadas en internación

Estudios y procedimientos realizados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 301b.[^datapackage][^snis-form-301b]

## Qué es

| | |
| --- | --- |
| Gestiones | 2024-2025 |
| Periodicidad | mensual |
| Municipios con registros | 46 |
| Desagregación | sexo |
| Filas | 1.473 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2024 | 521.127 |
| 2025 | 585.755 |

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
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/diagnostico_tratamiento/sesiones_de_fisioterapia_realizadas_en_internacion/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/diagnostico_tratamiento/sesiones_de_fisioterapia_realizadas_en_internacion/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/diagnostico_tratamiento/sesiones_de_fisioterapia_realizadas_en_internacion/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Seciones de fisioterapia realizadas](../../../servicios/diagnostico_tratamiento/sesiones_de_fisioterapia_realizadas/readme.md): 2015-2023, formulario 301b.
- [Seciones de fisioterapia realizadas en c.e](../../../servicios/diagnostico_tratamiento/seciones_de_fisioterapia_realizadas_en_c_e/readme.md): 2024-2025, formulario 301b.
- Sesiones de fisioterapia realizadas en internación (este dataset): 2024-2025, formulario 301b.

Hasta 2023 el formulario cuenta las sesiones de fisioterapia sin servicio; desde 2024, en consulta externa y en internación. Consultarlos juntos como una serie supone que los dos servicios suman lo mismo que el total anterior.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/diagnostico_tratamiento/sesiones_de_fisioterapia_realizadas/datos.parquet',
    'datos/servicios/diagnostico_tratamiento/seciones_de_fisioterapia_realizadas_en_c_e/datos.parquet',
    'datos/servicios/diagnostico_tratamiento/sesiones_de_fisioterapia_realizadas_en_internacion/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2024-2025 | 301b | N° de Sesiones de Fisioterapia realizadas en Internación |  |

[^datapackage]: Data Package de Sesiones de fisioterapia realizadas en internación (`datapackage.json`).
[^snis-form-301b]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301b (https://estadisticas.minsalud.gob.bo/Reportes/Form_301b_2025.aspx).
