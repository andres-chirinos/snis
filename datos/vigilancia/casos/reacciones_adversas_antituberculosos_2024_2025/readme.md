---
type: Dataset
title: "Reacciones adversas graves a fármacos antituberculosos (2024-2025)"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 302a."
resource: "/datos/vigilancia/casos/reacciones_adversas_antituberculosos_2024_2025/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "tuberculosis y lepra"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/reacciones_adversas_antituberculosos_2024_2025/datapackage.json"
    title: "Data Package de Reacciones adversas graves a fármacos antituberculosos (2024-2025)"
  - id: "snis-form-302a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Reacciones adversas graves a fármacos antituberculosos (2024-2025)"
  coverage:
    temporal:
      start: "2024-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/reacciones_adversas_antituberculosos_2024_2025/datapackage.json
      sha256: daf53bd46a2f2a0bc43bf547be72a21d5d142cd5740176d17c9ba3722754cdfb
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/reacciones_adversas_antituberculosos_2024_2025/datapackage.json
      sha256: daf53bd46a2f2a0bc43bf547be72a21d5d142cd5740176d17c9ba3722754cdfb
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/reacciones_adversas_antituberculosos_2024_2025/datos.parquet
      sha256: 4444a88dcd54191163e0094159c2abe96a8531ba2142f8cda0ff46ed920609b9
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 4388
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
      path: /datos/vigilancia/casos/reacciones_adversas_antituberculosos_2008_2023/readme.md
---
# Reacciones adversas graves a fármacos antituberculosos (2024-2025)

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 302a.[^datapackage][^snis-form-302a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2024-2025 |
| Periodicidad | semanal |
| Municipios con registros | 33 |
| Desagregación | gravedad, sexo, edad |
| Filas | 200 |

Valores de `gravedad` (gravedad):

- grave (2024-2025)

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2024 | 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |
| 2025 | 1-4, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2024 | 111 |
| 2025 | 96 |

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
| `gravedad` | string | Gravedad. |
| `sexo` | string | mujer u hombre. |
| `edad_desde` | number | Edad mínima de la banda, en años (6 meses = 0,5). |
| `edad_hasta` | number | Edad máxima de la banda, en años, sin incluir. Vacía si la banda no tiene límite. |
| `edad_grupo` | string | Banda de edad en texto corto: "<6m" (menos de 6 meses), "1-4", "60+". |
| `casos` | integer | Número de casos en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(casos) as casos
from 'datos/vigilancia/casos/reacciones_adversas_antituberculosos_2024_2025/datos.parquet'
group by gestion order by gestion;

-- Por gestión y gravedad
select gestion, gravedad, sum(casos) as casos
from 'datos/vigilancia/casos/reacciones_adversas_antituberculosos_2024_2025/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/reacciones_adversas_antituberculosos_2024_2025/datos.parquet'
where gestion = 2025 group by all order by casos desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Reacciones adversas a fármacos antituberculosos (2008-2023)](../../../vigilancia/casos/reacciones_adversas_antituberculosos_2008_2023/readme.md): 2008-2023, formulario 302, 302a.
- Reacciones adversas graves a fármacos antituberculosos (2024-2025) (este dataset): 2024-2025, formulario 302a.

Las categorías de `gravedad` cambian entre estos periodos; el readme de cada uno las lista. Consultarlos juntos como una serie supone que los conjuntos de categorías de cada periodo cuentan, en total, lo mismo.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(casos) as casos
from read_parquet([
    'datos/vigilancia/casos/reacciones_adversas_antituberculosos_2008_2023/datos.parquet',
    'datos/vigilancia/casos/reacciones_adversas_antituberculosos_2024_2025/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador. Los códigos CIE-10 son las categorías de 3 caracteres de los diagnósticos que esas reglas cuentan; los códigos completos están en `datapackage.json` (`snis.procedencia`).

| Gestiones | Formulario | Variable del tablero | SOAPS | CIE-10 |
| --- | --- | --- | --- | --- |
| 2024-2025 | 302a | 2. Reaccion Adversa a Farmacos Antituberculosos RAFA (graves) | 7.0.1 (2026) | Y40 Y41 |

[^datapackage]: Data Package de Reacciones adversas graves a fármacos antituberculosos (2024-2025) (`datapackage.json`).
[^snis-form-302a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx).
