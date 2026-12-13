---
type: Dataset
title: "Episodios psicóticos o esquizofrenia"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2018, 2020-2025. Fuente: SNIS, formularios 302b."
resource: "/datos/vigilancia/casos/psicosis_esquizofrenia/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "salud mental"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/psicosis_esquizofrenia/datapackage.json"
    title: "Data Package de Episodios psicóticos o esquizofrenia"
  - id: "snis-form-302b"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302b.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302b"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Episodios psicóticos o esquizofrenia"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/psicosis_esquizofrenia/datapackage.json
      sha256: f1cbb7f77118159a08bb068b7691c6848a62ae09166f0c0fbf1ca327d18cd461
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/psicosis_esquizofrenia/datapackage.json
      sha256: f1cbb7f77118159a08bb068b7691c6848a62ae09166f0c0fbf1ca327d18cd461
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/psicosis_esquizofrenia/datos.parquet
      sha256: fccfffff51bec52df632714aeb8a9deeab4486d97783aa8bf8cc6ca9fecc0ba5
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 80024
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
# Episodios psicóticos o esquizofrenia

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2018, 2020-2025. Fuente: SNIS, formularios 302b.[^datapackage][^snis-form-302b]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2018, 2020-2025 |
| Periodicidad | mensual |
| Municipios con registros | 259 |
| Desagregación | sexo, edad, nuevo o repetido |
| Filas | 25.898 |

Valores de `caso` (nuevo o repetido):

- nuevo (2015-2018, 2020-2025)
- repetido (2015-2018, 2020-2025)

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2015-2018 | 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |
| 2020-2025 | 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2015 | 7.255 |
| 2016 | 9.476 |
| 2017 | 12.762 |
| 2018 | 15.809 |
| 2020 | 8.439 |
| 2021 | 16.966 |
| 2022 | 23.623 |
| 2023 | 28.405 |
| 2024 | 33.098 |
| 2025 | 35.680 |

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
from 'datos/vigilancia/casos/psicosis_esquizofrenia/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(casos) as casos
from 'datos/vigilancia/casos/psicosis_esquizofrenia/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/psicosis_esquizofrenia/datos.parquet'
where gestion = 2025 group by all order by casos desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador. Los códigos CIE-10 son las categorías de 3 caracteres de los diagnósticos que esas reglas cuentan; los códigos completos están en `datapackage.json` (`snis.procedencia`).

| Gestiones | Formulario | Variable del tablero | SOAPS | CIE-10 |
| --- | --- | --- | --- | --- |
| 2015 | 302b | Episodios psicóticos/esquizofrenia | 3.0.1 (2016) | F20 F21 F22 F23 F24 F25 F28 F29 |
| 2016 | 302b | Episodios psicóticos/esquizofrenia | 3.0.2 (2016) | F20 F21 F22 F23 F24 F25 F28 F29 |
| 2017 | 302b | Episodios psicóticos/esquizofrenia | 4.0.0 (2018) | F20 F21 F22 F23 F24 F25 F28 F29 |
| 2018 | 302b | Episodios psicóticos/esquizofrenia | 4.0.1 (2018) | F20 F21 F22 F23 F24 F25 F28 F29 |
| 2020 | 302b | Episodios psicóticos/esquizofrenia | 5.0.1 (2020) | F20 F21 F22 F23 F24 F25 F28 F29 |
| 2021 | 302b | Episodios psicóticos/esquizofrenia | 6.0.0 (2021) | F20 F21 F22 F23 F24 F25 F28 F29 |
| 2022-2023 | 302b | Episodios psicóticos/esquizofrenia | 6.0.1 (2022) | F20 F21 F22 F23 F24 F25 F28 F29 |
| 2024-2025 | 302b | Episodios psicóticos/esquizofrenia | 7.0.1 (2026) | F05 F20 F21 F22 F23 F24 F25 F28 F29 F30 F60 |

[^datapackage]: Data Package de Episodios psicóticos o esquizofrenia (`datapackage.json`).
[^snis-form-302b]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302b (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302b.aspx).
