---
type: Dataset
title: "Trastornos por consumo de sustancias (2024-2025)"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 302b."
resource: "/datos/vigilancia/casos/trastornos_consumo_sustancias_2024_2025/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "salud mental"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/trastornos_consumo_sustancias_2024_2025/datapackage.json"
    title: "Data Package de Trastornos por consumo de sustancias (2024-2025)"
  - id: "snis-form-302b"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302b.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302b"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Trastornos por consumo de sustancias (2024-2025)"
  coverage:
    temporal:
      start: "2024-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/trastornos_consumo_sustancias_2024_2025/datapackage.json
      sha256: 2accbf6b62affeddaa9e4e093fe0ef0306368bad532c15e7ca9283fb582228ed
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/trastornos_consumo_sustancias_2024_2025/datapackage.json
      sha256: 2accbf6b62affeddaa9e4e093fe0ef0306368bad532c15e7ca9283fb582228ed
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/trastornos_consumo_sustancias_2024_2025/datos.parquet
      sha256: e153af79c0d547b0f52b8435f6999bae93bc21695c742e800a8c6acecacf8195
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 18186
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
      path: /datos/vigilancia/casos/trastornos_consumo_sustancias_2015_2023/readme.md
---
# Trastornos por consumo de sustancias (2024-2025)

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 302b.[^datapackage][^snis-form-302b]

## Qué es

| | |
| --- | --- |
| Gestiones | 2024-2025 |
| Periodicidad | mensual |
| Municipios con registros | 118 |
| Desagregación | sustancia, sexo, edad, nuevo o repetido |
| Filas | 4.560 |

Valores de `sustancia` (sustancia):

- alucinógenas (2024-2025)
- depresoras (2024-2025)
- estimulantes (2024-2025)

Valores de `caso` (nuevo o repetido):

- nuevo (2024-2025)
- repetido (2024-2025)

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2024-2025 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2024 | 8.843 |
| 2025 | 11.292 |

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
| `sustancia` | string | Sustancia. |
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
from 'datos/vigilancia/casos/trastornos_consumo_sustancias_2024_2025/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sustancia
select gestion, sustancia, sum(casos) as casos
from 'datos/vigilancia/casos/trastornos_consumo_sustancias_2024_2025/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/trastornos_consumo_sustancias_2024_2025/datos.parquet'
where gestion = 2025 group by all order by casos desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Trastornos del comportamiento por consumo de sustancias (2015-2023)](../../../vigilancia/casos/trastornos_consumo_sustancias_2015_2023/readme.md): 2015-2023, formulario 302b.
- Trastornos por consumo de sustancias (2024-2025) (este dataset): 2024-2025, formulario 302b.

Las categorías de `sustancia` cambian entre estos periodos; el readme de cada uno las lista. Consultarlos juntos como una serie supone que los conjuntos de categorías de cada periodo cuentan, en total, lo mismo.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(casos) as casos
from read_parquet([
    'datos/vigilancia/casos/trastornos_consumo_sustancias_2015_2023/datos.parquet',
    'datos/vigilancia/casos/trastornos_consumo_sustancias_2024_2025/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador. Los códigos CIE-10 son las categorías de 3 caracteres de los diagnósticos que esas reglas cuentan; los códigos completos están en `datapackage.json` (`snis.procedencia`).

| Gestiones | Formulario | Variable del tablero | SOAPS | CIE-10 |
| --- | --- | --- | --- | --- |
| 2024-2025 | 302b | Trastornos de mentales y de comportamiento por con | 7.0.1 (2026) | F13 F14 F15 F16 F17 F18 F19 G31 |

[^datapackage]: Data Package de Trastornos por consumo de sustancias (2024-2025) (`datapackage.json`).
[^snis-form-302b]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302b (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302b.aspx).
