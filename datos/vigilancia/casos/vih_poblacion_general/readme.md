---
type: Dataset
title: "VIH reactivo en la población general"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2010-2025. Fuente: SNIS, formularios 302, 302a."
resource: "/datos/vigilancia/casos/vih_poblacion_general/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "transmisión sexual"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/vih_poblacion_general/datapackage.json"
    title: "Data Package de VIH reactivo en la población general"
  - id: "snis-form-302"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302"
  - id: "snis-form-302a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "VIH reactivo en la población general"
  coverage:
    temporal:
      start: "2010-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/vih_poblacion_general/datapackage.json
      sha256: 7d5b8542f62116aa35b84958378c1a2d4295344b649ab42039dd809e2e5fdc90
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/vih_poblacion_general/datapackage.json
      sha256: 7d5b8542f62116aa35b84958378c1a2d4295344b649ab42039dd809e2e5fdc90
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/vih_poblacion_general/datos.parquet
      sha256: ec8c3e4c0826b6a9144bc5db31f04ba5decef7c9b1263b016fd62ad7ddd64f5d
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 69502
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
# VIH reactivo en la población general

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2010-2025. Fuente: SNIS, formularios 302, 302a.[^datapackage][^snis-form-302][^snis-form-302a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2010-2025 |
| Periodicidad | semanal |
| Municipios con registros | 243 |
| Desagregación | sexo, edad |
| Filas | 21.246 |

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2010-2014 | <1, 1-4, 5-9, 10-20, 21-59, 60+ |
| 2015 | 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |
| 2016 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |
| 2017 | <6m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |
| 2018 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |
| 2019 | 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |
| 2020 | <6m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |
| 2021-2025 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2010 | 649 |
| 2011 | 1.019 |
| 2012 | 621 |
| 2013 | 957 |
| 2014 | 2.192 |
| 2015 | 4.195 |
| 2016 | 5.916 |
| 2017 | 3.817 |
| 2018 | 4.677 |
| 2019 | 4.471 |
| 2020 | 2.228 |
| 2021 | 4.681 |
| 2022 | 4.049 |
| 2023 | 5.720 |
| 2024 | 4.819 |
| 2025 | 3.791 |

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
| `sexo` | string | mujer u hombre. |
| `edad_desde` | number | Edad mínima de la banda, en años (6 meses = 0,5). |
| `edad_hasta` | number | Edad máxima de la banda, en años, sin incluir. Vacía si la banda no tiene límite. |
| `edad_grupo` | string | Banda de edad en texto corto: "<6m" (menos de 6 meses), "1-4", "60+". |
| `casos` | integer | Número de casos en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(casos) as casos
from 'datos/vigilancia/casos/vih_poblacion_general/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(casos) as casos
from 'datos/vigilancia/casos/vih_poblacion_general/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/vih_poblacion_general/datos.parquet'
where gestion = 2025 group by all order by casos desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador. Los códigos CIE-10 son las categorías de 3 caracteres de los diagnósticos que esas reglas cuentan; los códigos completos están en `datapackage.json` (`snis.procedencia`).

| Gestiones | Formulario | Variable del tablero | SOAPS | CIE-10 |
| --- | --- | --- | --- | --- |
| 2010-2013 | 302 | VIH Población en General | 1.0.4 (2013) | B20 B21 B22 B23 B24 |
| 2014 | 302 | VIH Población en General | 2.0.0 (2014) | B20 B21 B22 B23 B24 |
| 2015 | 302a | Prueba rápida reactiva de VIH en Población en General | 3.0.1 (2016) | R75 |
| 2016 | 302a | Prueba rápida reactiva de VIH en Población en General | 3.0.2 (2016) | R75 |
| 2017 | 302a | Prueba rápida reactiva de VIH en Población en General | 4.0.0 (2018) | R75 |
| 2018 | 302a | Prueba rápida reactiva de VIH en Población en General | 4.0.1 (2018) | R75 |
| 2019-2020 | 302a | Prueba rápida reactiva de VIH en Población en General | 5.0.1 (2020) | R75 |
| 2021 | 302a | Prueba rápida reactiva de VIH en Población en General | 6.0.0 (2021) | R75 |
| 2022-2023 | 302a | Prueba rápida reactiva de VIH en Población en General | 6.0.1 (2022) | R75 |
| 2024-2025 | 302a | 8. Prueba rápida reactiva de VIH en Población en General | 7.0.1 (2026) | R75 |

[^datapackage]: Data Package de VIH reactivo en la población general (`datapackage.json`).
[^snis-form-302]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302 (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2014_2.aspx).
[^snis-form-302a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx).
