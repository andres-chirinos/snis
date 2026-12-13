---
type: Dataset
title: "Enfermedad pulmonar obstructiva crónica (EPOC)"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2018, 2020-2025. Fuente: SNIS, formularios 302b."
resource: "/datos/vigilancia/casos/epoc/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "enfermedad no transmisible"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/epoc/datapackage.json"
    title: "Data Package de Enfermedad pulmonar obstructiva crónica (EPOC)"
  - id: "snis-form-302b"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302b.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302b"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Enfermedad pulmonar obstructiva crónica (EPOC)"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/epoc/datapackage.json
      sha256: 10c4b958e11ac752cf72de52654586685c258d48041ab7a027ce2e8b99e19503
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/epoc/datapackage.json
      sha256: 10c4b958e11ac752cf72de52654586685c258d48041ab7a027ce2e8b99e19503
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/epoc/datos.parquet
      sha256: 7c873649de50cb2a54949b50f26015f35204cf6fa41c48d12ce7cc8724245f25
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 80568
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
---
# Enfermedad pulmonar obstructiva crónica (EPOC)

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2018, 2020-2025. Fuente: SNIS, formularios 302b.[^datapackage][^snis-form-302b]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2018, 2020-2025 |
| Periodicidad | mensual |
| Municipios con registros | 284 |
| Desagregación | sexo, edad, nuevo o repetido |
| Filas | 25.003 |

Valores de `caso` (nuevo o repetido):

- nuevo (2015-2018, 2020-2025)
- repetido (2015-2018, 2020-2025)

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2015-2018 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |
| 2020-2025 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2015 | 8.866 |
| 2016 | 11.510 |
| 2017 | 11.747 |
| 2018 | 14.281 |
| 2020 | 5.037 |
| 2021 | 7.993 |
| 2022 | 10.289 |
| 2023 | 13.463 |
| 2024 | 16.858 |
| 2025 | 17.638 |

## Cómo utilizar

Cada fila da el número de casos de un periodo, un municipio y una población. Para obtener un total, sume las filas: el dataset no tiene filas de total. Una combinación sin fila significa que no hubo registros. Las convenciones de tiempo, territorio y población están en el [catálogo](../../../README.md#cómo-leer-los-datos).

| Columna | Tipo | Descripción |
| --- | --- | --- |
| `gestion` | integer | Año calendario (gestión) del registro. |
| `mes` | integer | Mes, de 1 a 12. |
| `fecha_inicio` | date | Primer día de la semana o del mes. |
| `departamento` | string | Nombre del departamento. |
| `municipio` | string | Nombre del municipio. |
| `municipio_codigo` | string | Código del municipio, 6 dígitos: departamento (2), provincia (2) y municipio (2). |
| `sexo` | string | mujer u hombre. |
| `edad_desde` | number | Edad mínima de la banda, en años (6 meses = 0,5). |
| `edad_hasta` | number | Edad máxima de la banda, en años, sin incluir. Vacía si la banda no tiene límite. |
| `edad_grupo` | string | Banda de edad en texto corto: "<6m" (menos de 6 meses), "1-4", "60+". |
| `caso` | string | nuevo, repetido, seguimiento o primera, como lo registra el formulario. |
| `casos` | integer | Número de casos en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(casos) as casos
from 'datos/vigilancia/casos/epoc/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(casos) as casos
from 'datos/vigilancia/casos/epoc/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/epoc/datos.parquet'
where gestion = 2025 group by all order by casos desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador. Los códigos CIE-10 son las categorías de 3 caracteres de los diagnósticos que esas reglas cuentan; los códigos completos están en `datapackage.json` (`snis.procedencia`).

| Gestiones | Formulario | Variable del tablero | SOAPS | CIE-10 |
| --- | --- | --- | --- | --- |
| 2015 | 302b | Enfermedad Pulmonar Obstructiva Cronica (EPOC) | 3.0.1 (2016) | J44 |
| 2016 | 302b | Enfermedad Pulmonar Obstructiva Cronica (EPOC) | 3.0.2 (2016) | J44 |
| 2017 | 302b | Enfermedad Pulmonar Obstructiva Cronica (EPOC) | 4.0.0 (2018) | J44 |
| 2018 | 302b | Enfermedad Pulmonar Obstructiva Cronica (EPOC) | 4.0.1 (2018) | J44 |
| 2020 | 302b | Enfermedad Pulmonar Obstructiva Cronica (EPOC) | 5.0.1 (2020) | J44 |
| 2021 | 302b | Enfermedad Pulmonar Obstructiva Cronica (EPOC) | 6.0.0 (2021) | J44 |
| 2022-2023 | 302b | Enfermedad Pulmonar Obstructiva Cronica (EPOC) | 6.0.1 (2022) | J44 |
| 2024-2025 | 302b | Enfermedad Pulmonar Obstructiva Cronica (EPOC) | 7.0.1 (2026) | J44 |

[^datapackage]: Data Package de Enfermedad pulmonar obstructiva crónica (EPOC) (`datapackage.json`).
[^snis-form-302b]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302b (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302b.aspx).
