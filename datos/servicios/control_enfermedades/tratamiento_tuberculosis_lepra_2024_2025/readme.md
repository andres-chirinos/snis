---
type: Dataset
title: "Tratamientos iniciados de tuberculosis y lepra (2024-2025)"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2024_2025/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2024_2025/datapackage.json"
    title: "Data Package de Tratamientos iniciados de tuberculosis y lepra (2024-2025)"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Tratamientos iniciados de tuberculosis y lepra (2024-2025)"
  coverage:
    temporal:
      start: "2024-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2024_2025/datapackage.json
      sha256: 41d55b234db45bb72f318ee59618b59a54ca87bc5f0747d959124edd00004350
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2024_2025/datapackage.json
      sha256: 41d55b234db45bb72f318ee59618b59a54ca87bc5f0747d959124edd00004350
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2024_2025/datos.parquet
      sha256: f19c613a2832fbdbb4e7fc270d12537eb0fd226f45db66b9b9dee27d3f60a1f0
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 18512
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
      path: /datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2001_2009/readme.md
    - predicate: skos:related
      path: /datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2010_2023/readme.md
---
# Tratamientos iniciados de tuberculosis y lepra (2024-2025)

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2024-2025 |
| Periodicidad | mensual |
| Municipios con registros | 292 |
| Desagregación | esquema, sexo |
| Filas | 4.370 |

Valores de `esquema` (esquema):

- de tb sensible (2024-2025)
- modificado para tb (2024-2025)
- multibacilar (2024-2025)
- paucibacilar (2024-2025)

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2024 | 9.676 |
| 2025 | 11.771 |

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
| `sexo` | string | mujer u hombre. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2024_2025/datos.parquet'
group by gestion order by gestion;

-- Por gestión y esquema
select gestion, esquema, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2024_2025/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2024_2025/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Tratamientos iniciados de tuberculosis y lepra (2001-2009)](../../../servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2001_2009/readme.md): 2001-2009, formulario 301.
- [Tratamientos iniciados de tuberculosis y lepra (2010-2023)](../../../servicios/control_enfermedades/tratamiento_tuberculosis_lepra_2010_2023/readme.md): 2010-2023, formulario 301, 301a.
- Tratamientos iniciados de tuberculosis y lepra (2024-2025) (este dataset): 2024-2025, formulario 301a.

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
| 2024-2025 | 301a | Tratamientos iniciados con esquema de TB sensible; Tratamientos iniciados con esquema modificado para TB; Tratamientos iniciados con esquema multibacilar; Tratamientos iniciados con esquema paucibacilar | 7.0.1 (2026) |

[^datapackage]: Data Package de Tratamientos iniciados de tuberculosis y lepra (2024-2025) (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
