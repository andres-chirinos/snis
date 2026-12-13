---
type: Dataset
title: "Lesiones autoinfligidas y violencia colectiva (2015-2023)"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2015-2023. Fuente: SNIS, formularios 302a."
resource: "/datos/vigilancia/casos/lesiones_autoinfligidas_violencia_colectiva_2015_2023/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "violencia"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/lesiones_autoinfligidas_violencia_colectiva_2015_2023/datapackage.json"
    title: "Data Package de Lesiones autoinfligidas y violencia colectiva (2015-2023)"
  - id: "snis-form-302a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2023_302a.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Lesiones autoinfligidas y violencia colectiva (2015-2023)"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2023-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/lesiones_autoinfligidas_violencia_colectiva_2015_2023/datapackage.json
      sha256: cd49b25f26399f7d93f19a93ccba6e4faa5a6526ece479dd1aa202736bb87119
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/lesiones_autoinfligidas_violencia_colectiva_2015_2023/datapackage.json
      sha256: cd49b25f26399f7d93f19a93ccba6e4faa5a6526ece479dd1aa202736bb87119
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/lesiones_autoinfligidas_violencia_colectiva_2015_2023/datos.parquet
      sha256: 9cc03d034b1b1100bba1bc8067c1ad68b669bf31a309f0dc5e6c65ba41878b06
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 121022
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
      path: /datos/vigilancia/casos/lesiones_autoinfligidas_violencia_colectiva_2024_2025/readme.md
---
# Lesiones autoinfligidas y violencia colectiva (2015-2023)

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2015-2023. Fuente: SNIS, formularios 302a.[^datapackage][^snis-form-302a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2023 |
| Periodicidad | semanal |
| Municipios con registros | 304 |
| Desagregación | sexo, edad |
| Filas | 36.860 |

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2015-2023 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2015 | 8.954 |
| 2016 | 8.477 |
| 2017 | 10.439 |
| 2018 | 11.048 |
| 2019 | 10.490 |
| 2020 | 5.038 |
| 2021 | 4.951 |
| 2022 | 6.869 |
| 2023 | 6.469 |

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
from 'datos/vigilancia/casos/lesiones_autoinfligidas_violencia_colectiva_2015_2023/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(casos) as casos
from 'datos/vigilancia/casos/lesiones_autoinfligidas_violencia_colectiva_2015_2023/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/lesiones_autoinfligidas_violencia_colectiva_2015_2023/datos.parquet'
where gestion = 2023 group by all order by casos desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- Lesiones autoinfligidas y violencia colectiva (2015-2023) (este dataset): 2015-2023, formulario 302a.
- [Lesiones autoinfligidas y violencia colectiva (2024-2025)](../../../vigilancia/casos/lesiones_autoinfligidas_violencia_colectiva_2024_2025/readme.md): 2024-2025, formulario 302a.

Las categorías de `tipo` cambian entre estos periodos; el readme de cada uno las lista. Consultarlos juntos como una serie supone que los conjuntos de categorías de cada periodo cuentan, en total, lo mismo.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(casos) as casos
from read_parquet([
    'datos/vigilancia/casos/lesiones_autoinfligidas_violencia_colectiva_2015_2023/datos.parquet',
    'datos/vigilancia/casos/lesiones_autoinfligidas_violencia_colectiva_2024_2025/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador. Los códigos CIE-10 son las categorías de 3 caracteres de los diagnósticos que esas reglas cuentan; los códigos completos están en `datapackage.json` (`snis.procedencia`).

| Gestiones | Formulario | Variable del tablero | SOAPS | CIE-10 |
| --- | --- | --- | --- | --- |
| 2015 | 302a | Otras violencias por lesiones autoinflingidas y colectivas | 3.0.1 (2016) | T74 Y07 |
| 2016 | 302a | Otras violencias por lesiones autoinflingidas y colectivas | 3.0.2 (2016) | T74 Y07 |
| 2017 | 302a | Otras violencias por lesiones autoinflingidas y colectivas | 4.0.0 (2018) | T74 Y07 |
| 2018 | 302a | Otras violencias por lesiones autoinflingidas y colectivas | 4.0.1 (2018) | T74 Y01 Y02 Y03 Y04 Y07 Y08 |
| 2019-2020 | 302a | Otras violencias por lesiones autoinflingidas y colectivas | 5.0.1 (2020) | T74 Y01 Y02 Y03 Y04 Y07 Y08 |
| 2021 | 302a | Otras violencias por lesiones autoinflingidas y colectivas | 6.0.0 (2021) | T74 Y01 Y02 Y03 Y04 Y07 Y08 |
| 2022-2023 | 302a | Otras violencias por lesiones autoinflingidas y colectivas | 6.0.1 (2022) | Y01 Y02 Y03 Y04 Y08 |

[^datapackage]: Data Package de Lesiones autoinfligidas y violencia colectiva (2015-2023) (`datapackage.json`).
[^snis-form-302a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2023_302a.aspx).
