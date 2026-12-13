---
type: Dataset
title: "Eventos supuestamente atribuidos a la vacunación (ESAVI)"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2021-2025. Fuente: SNIS, formularios 302a."
resource: "/datos/vigilancia/casos/esavi/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "inmunoprevenible"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/esavi/datapackage.json"
    title: "Data Package de Eventos supuestamente atribuidos a la vacunación (ESAVI)"
  - id: "snis-form-302a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Eventos supuestamente atribuidos a la vacunación (ESAVI)"
  coverage:
    temporal:
      start: "2021-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/esavi/datapackage.json
      sha256: 1ff4960be9b23090cd33b99e6952119bbd5edf519eea4a9e084c59b949b87194
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/esavi/datapackage.json
      sha256: 1ff4960be9b23090cd33b99e6952119bbd5edf519eea4a9e084c59b949b87194
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/esavi/datos.parquet
      sha256: 432d6fe22756bd8a517b4913021b47fae8dc6587d44a380bdf85672f19b626d7
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 12895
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
# Eventos supuestamente atribuidos a la vacunación (ESAVI)

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2021-2025. Fuente: SNIS, formularios 302a.[^datapackage][^snis-form-302a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2021-2025 |
| Periodicidad | semanal |
| Municipios con registros | 135 |
| Desagregación | sexo, edad |
| Filas | 1.824 |

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2021-2025 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2021 | 3.827 |
| 2022 | 413 |
| 2023 | 66 |
| 2024 | 109 |
| 2025 | 193 |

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
from 'datos/vigilancia/casos/esavi/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(casos) as casos
from 'datos/vigilancia/casos/esavi/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/esavi/datos.parquet'
where gestion = 2025 group by all order by casos desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador. Los códigos CIE-10 son las categorías de 3 caracteres de los diagnósticos que esas reglas cuentan; los códigos completos están en `datapackage.json` (`snis.procedencia`).

| Gestiones | Formulario | Variable del tablero | SOAPS | CIE-10 |
| --- | --- | --- | --- | --- |
| 2021 | 302a | ESAVI (Eventos supuestamente atribuidos a la Vacunación y/o Inmunización) | 6.0.0 (2021) | T88 U12 |
| 2022-2023 | 302a | ESAVI (Eventos supuestamente atribuidos a la Vacunación y/o Inmunización) | 6.0.1 (2022) | T88 U12 |
| 2024 | 302a | ESAVI (Eventos supuestamente atribuidos a la Vacunación y/o Inmunización) | 7.0.1 (2026) | T88 U12 |
| 2025 | 302a | 25. ESAVI (Eventos supuestamente atribuidos a la Vacunación y/o Inmunización) | 7.0.1 (2026) | T88 U12 |

[^datapackage]: Data Package de Eventos supuestamente atribuidos a la vacunación (ESAVI) (`datapackage.json`).
[^snis-form-302a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx).
