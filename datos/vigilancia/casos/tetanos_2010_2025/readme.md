---
type: Dataset
title: "Tétanos (neonatal y del adulto) (2010-2025)"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2010-2025. Fuente: SNIS, formularios 302, 302a."
resource: "/datos/vigilancia/casos/tetanos_2010_2025/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "inmunoprevenible"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/tetanos_2010_2025/datapackage.json"
    title: "Data Package de Tétanos (neonatal y del adulto) (2010-2025)"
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
      es: "Tétanos (neonatal y del adulto) (2010-2025)"
  coverage:
    temporal:
      start: "2010-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/tetanos_2010_2025/datapackage.json
      sha256: c6ecc79d1aa7c7073e6c2d280b4d5588fe8c5d1d1a97de52c7a22755035ec365
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/tetanos_2010_2025/datapackage.json
      sha256: c6ecc79d1aa7c7073e6c2d280b4d5588fe8c5d1d1a97de52c7a22755035ec365
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/tetanos_2010_2025/datos.parquet
      sha256: 12d0e5cca741a993e494da94988c6da0a478f39b4387d67bc7201aedcc4d92a0
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 9521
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
      path: /datos/vigilancia/casos/tetanos_2001_2009/readme.md
---
# Tétanos (neonatal y del adulto) (2010-2025)

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2010-2025. Fuente: SNIS, formularios 302, 302a.[^datapackage][^snis-form-302][^snis-form-302a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2010-2025 |
| Periodicidad | semanal |
| Municipios con registros | 126 |
| Desagregación | sexo, edad |
| Filas | 821 |

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2010 | 1-4, 5-9, 10-20, 21-59, 60+ |
| 2011 | <1, 5-9, 10-20, 21-59, 60+ |
| 2012 | <1, 1-4, 5-9, 10-20, 21-59, 60+ |
| 2013 | <1, 1-4, 5-9, 10-20, 21-59 |
| 2014 | <1, 1-4, 5-9, 10-20, 21-59, 60+ |
| 2015-2016 | <6m, 6-11m, 1-4, 5-9, 10-14, 20-39, 40-49, 50-59, 60+ |
| 2017-2021 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |
| 2022 | <6m, 6-11m, 1-4, 5-9, 15-19, 20-39, 40-49, 50-59, 60+ |
| 2023-2024 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |
| 2025 | 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2010 | 25 |
| 2011 | 23 |
| 2012 | 39 |
| 2013 | 26 |
| 2014 | 58 |
| 2015 | 88 |
| 2016 | 65 |
| 2017 | 91 |
| 2018 | 127 |
| 2019 | 40 |
| 2020 | 47 |
| 2021 | 77 |
| 2022 | 59 |
| 2023 | 56 |
| 2024 | 87 |
| 2025 | 90 |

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
from 'datos/vigilancia/casos/tetanos_2010_2025/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(casos) as casos
from 'datos/vigilancia/casos/tetanos_2010_2025/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/tetanos_2010_2025/datos.parquet'
where gestion = 2025 group by all order by casos desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Tétanos (2001-2009)](../../../vigilancia/casos/tetanos_2001_2009/readme.md): 2001-2009, formulario 302.
- Tétanos (neonatal y del adulto) (2010-2025) (este dataset): 2010-2025, formulario 302, 302a.

Las categorías de `tipo` cambian entre estos periodos; el readme de cada uno las lista. Consultarlos juntos como una serie supone que los conjuntos de categorías de cada periodo cuentan, en total, lo mismo.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(casos) as casos
from read_parquet([
    'datos/vigilancia/casos/tetanos_2001_2009/datos.parquet',
    'datos/vigilancia/casos/tetanos_2010_2025/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador. Los códigos CIE-10 son las categorías de 3 caracteres de los diagnósticos que esas reglas cuentan; los códigos completos están en `datapackage.json` (`snis.procedencia`).

| Gestiones | Formulario | Variable del tablero | SOAPS | CIE-10 |
| --- | --- | --- | --- | --- |
| 2010-2013 | 302 | Tétanos neonatal / adulto | 1.0.4 (2013) | A33 A34 A35 |
| 2014 | 302 | Tétanos neonatal / adulto | 2.0.0 (2014) | A33 A34 A35 |
| 2015 | 302a | Tétanos neonatal / adulto | 3.0.1 (2016) | A33 A34 A35 |
| 2016 | 302a | Tétanos neonatal / adulto | 3.0.2 (2016) | A33 A34 A35 |
| 2017 | 302a | Tétanos neonatal / adulto | 4.0.0 (2018) | A33 A34 A35 |
| 2018 | 302a | Tétanos neonatal / adulto | 4.0.1 (2018) | A33 A34 A35 |
| 2019-2020 | 302a | Tétanos neonatal / adulto | 5.0.1 (2020) | A33 A34 A35 |
| 2021 | 302a | Tétanos neonatal / adulto | 6.0.0 (2021) | A33 A34 A35 |
| 2022-2023 | 302a | Tétanos neonatal / adulto | 6.0.1 (2022) | A33 A34 A35 |
| 2024-2025 | 302a | 1. Tétanos neonatal / adulto | 7.0.1 (2026) | A33 A34 A35 |

[^datapackage]: Data Package de Tétanos (neonatal y del adulto) (2010-2025) (`datapackage.json`).
[^snis-form-302]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302 (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2014_2.aspx).
[^snis-form-302a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx).
