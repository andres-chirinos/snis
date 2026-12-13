---
type: Dataset
title: "Mujeres embarazadas con prueba rápida VIH (1ra prueba)"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/control_enfermedades/mujeres_embarazadas_con_prueba_rapida_vih_1ra_prueba/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/mujeres_embarazadas_con_prueba_rapida_vih_1ra_prueba/datapackage.json"
    title: "Data Package de Mujeres embarazadas con prueba rápida VIH (1ra prueba)"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Mujeres embarazadas con prueba rápida VIH (1ra prueba)"
  coverage:
    temporal:
      start: "2024-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/mujeres_embarazadas_con_prueba_rapida_vih_1ra_prueba/datapackage.json
      sha256: 02e6fe3345d5afaf22dcf3973a1eaaaa1add3a39e0e9c3884629e24425931662
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/mujeres_embarazadas_con_prueba_rapida_vih_1ra_prueba/datapackage.json
      sha256: 02e6fe3345d5afaf22dcf3973a1eaaaa1add3a39e0e9c3884629e24425931662
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/mujeres_embarazadas_con_prueba_rapida_vih_1ra_prueba/datos.parquet
      sha256: 477fe98468fd17019fa370b8995885b5c800292a753dc8bf3d2ba528610e0d77
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 23448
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
      path: /datos/servicios/control_enfermedades/vih_mujeres_embarazadas_con_prueba_rapida/readme.md
    - predicate: skos:related
      path: /datos/servicios/control_enfermedades/mujeres_embarazadas_con_prueba_rapida_vih_2da_prueba/readme.md
---
# Mujeres embarazadas con prueba rápida VIH (1ra prueba)

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2024-2025 |
| Periodicidad | mensual |
| Municipios con registros | 329 |
| Desagregación | sexo |
| Filas | 6.583 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2024 | 224.891 |
| 2025 | 216.465 |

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
from 'datos/servicios/control_enfermedades/mujeres_embarazadas_con_prueba_rapida_vih_1ra_prueba/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/mujeres_embarazadas_con_prueba_rapida_vih_1ra_prueba/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/mujeres_embarazadas_con_prueba_rapida_vih_1ra_prueba/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [VIH: mujeres embarazadas con prueba rápida](../../../servicios/control_enfermedades/vih_mujeres_embarazadas_con_prueba_rapida/readme.md): 2010-2023, formulario 301, 301a.
- Mujeres embarazadas con prueba rápida VIH (1ra prueba) (este dataset): 2024-2025, formulario 301a.
- [Mujeres embarazadas con prueba rápida VIH (2da prueba)](../../../servicios/control_enfermedades/mujeres_embarazadas_con_prueba_rapida_vih_2da_prueba/readme.md): 2024-2025, formulario 301a.

Hasta 2023 el formulario cuenta embarazadas con prueba rápida de VIH; desde 2024, embarazadas con primera y con segunda prueba. Consultarlos juntos como una serie supone que la primera y la segunda prueba suman lo mismo que el total anterior; una mujer con las dos pruebas se cuenta dos veces.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/control_enfermedades/vih_mujeres_embarazadas_con_prueba_rapida/datos.parquet',
    'datos/servicios/control_enfermedades/mujeres_embarazadas_con_prueba_rapida_vih_1ra_prueba/datos.parquet',
    'datos/servicios/control_enfermedades/mujeres_embarazadas_con_prueba_rapida_vih_2da_prueba/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2024-2025 | 301a | 1. Nº de Mujeres Embarazadas con Prueba Rápida VIH (1ra Prueba) | 7.0.1 (2026) |

[^datapackage]: Data Package de Mujeres embarazadas con prueba rápida VIH (1ra prueba) (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
