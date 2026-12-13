---
type: Dataset
title: "Obesidad"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2018, 2020-2025. Fuente: SNIS, formularios 302b."
resource: "/datos/vigilancia/casos/obesidad/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "enfermedad no transmisible"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/obesidad/datapackage.json"
    title: "Data Package de Obesidad"
  - id: "snis-form-302b"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302b.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302b"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Obesidad"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/obesidad/datapackage.json
      sha256: 925c47e9873bd310038a6d287381f7ecb1e799197a55e9aaed3572183d3a23e2
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/obesidad/datapackage.json
      sha256: 925c47e9873bd310038a6d287381f7ecb1e799197a55e9aaed3572183d3a23e2
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/obesidad/datos.parquet
      sha256: 9adeedb96d974eb45d6730d5f670e09b6f25899efecf4066b5174a175a5c8ad3
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 414848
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
# Obesidad

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2018, 2020-2025. Fuente: SNIS, formularios 302b.[^datapackage][^snis-form-302b]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2018, 2020-2025 |
| Periodicidad | mensual |
| Municipios con registros | 339 |
| Desagregación | sexo, edad, nuevo o repetido |
| Filas | 142.973 |

Valores de `caso` (nuevo o repetido):

- nuevo (2015-2018, 2020-2025)
- repetido (2015-2018, 2020-2025)

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2015-2018 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |
| 2020-2024 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |
| 2025 | 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2015 | 82.476 |
| 2016 | 104.187 |
| 2017 | 109.395 |
| 2018 | 130.312 |
| 2020 | 84.839 |
| 2021 | 135.988 |
| 2022 | 184.658 |
| 2023 | 251.742 |
| 2024 | 269.338 |
| 2025 | 287.218 |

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
from 'datos/vigilancia/casos/obesidad/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(casos) as casos
from 'datos/vigilancia/casos/obesidad/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/obesidad/datos.parquet'
where gestion = 2025 group by all order by casos desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador. Los códigos CIE-10 son las categorías de 3 caracteres de los diagnósticos que esas reglas cuentan; los códigos completos están en `datapackage.json` (`snis.procedencia`).

| Gestiones | Formulario | Variable del tablero | SOAPS | CIE-10 |
| --- | --- | --- | --- | --- |
| 2015 | 302b | Obesidad | 3.0.1 (2016) | E65 E66 E67 E68 |
| 2016 | 302b | Obesidad | 3.0.2 (2016) | E65 E66 E67 E68 |
| 2017 | 302b | Obesidad | 4.0.0 (2018) | E65 E66 E67 E68 |
| 2018 | 302b | Obesidad | 4.0.1 (2018) | E65 E66 E67 E68 |
| 2020 | 302b | Obesidad | 5.0.1 (2020) | E65 E66 E67 E68 |
| 2021 | 302b | Obesidad | 6.0.0 (2021) | E65 E66 E67 E68 |
| 2022-2023 | 302b | Obesidad | 6.0.1 (2022) | E65 E66 E67 E68 |
| 2024-2025 | 302b | Obesidad | 7.0.1 (2026) | E66 |

[^datapackage]: Data Package de Obesidad (`datapackage.json`).
[^snis-form-302b]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302b (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302b.aspx).
