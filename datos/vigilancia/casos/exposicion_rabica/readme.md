---
type: Dataset
title: "Personas expuestas al virus rábico (mordeduras)"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2004-2025. Fuente: SNIS, formularios 302, 302a."
resource: "/datos/vigilancia/casos/exposicion_rabica/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "lesiones por animales"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/exposicion_rabica/datapackage.json"
    title: "Data Package de Personas expuestas al virus rábico (mordeduras)"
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
      es: "Personas expuestas al virus rábico (mordeduras)"
  coverage:
    temporal:
      start: "2004-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/exposicion_rabica/datapackage.json
      sha256: 3abee1700a83983c65458c3a8ec1527391dee549055f66abc5c602cb5e578bd8
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/exposicion_rabica/datapackage.json
      sha256: 3abee1700a83983c65458c3a8ec1527391dee549055f66abc5c602cb5e578bd8
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/exposicion_rabica/datos.parquet
      sha256: 705c456974091b299d5bd76da2e1ac9cb8b2aebfe74f0a9d57de7517760b099b
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 973915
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
# Personas expuestas al virus rábico (mordeduras)

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2004-2025. Fuente: SNIS, formularios 302, 302a.[^datapackage][^snis-form-302][^snis-form-302a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2004-2025 |
| Periodicidad | semanal |
| Municipios con registros | 342 |
| Desagregación | sexo, edad |
| Filas | 348.115 |

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2008-2014 | <1, 1-4, 5-9, 10-20, 21-59, 60+ |
| 2015-2025 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2004 | 19.680 |
| 2005 | 28.499 |
| 2006 | 31.700 |
| 2007 | 31.032 |
| 2008 | 38.426 |
| 2009 | 34.131 |
| 2010 | 29.035 |
| 2011 | 35.347 |
| 2012 | 38.988 |
| 2013 | 41.233 |
| 2014 | 42.389 |
| 2015 | 51.334 |
| 2016 | 51.530 |
| 2017 | 66.201 |
| 2018 | 73.277 |
| 2019 | 64.387 |
| 2020 | 41.750 |
| 2021 | 48.365 |
| 2022 | 56.717 |
| 2023 | 68.397 |
| 2024 | 69.550 |
| 2025 | 76.347 |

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
from 'datos/vigilancia/casos/exposicion_rabica/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(casos) as casos
from 'datos/vigilancia/casos/exposicion_rabica/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/exposicion_rabica/datos.parquet'
where gestion = 2025 group by all order by casos desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador. Los códigos CIE-10 son las categorías de 3 caracteres de los diagnósticos que esas reglas cuentan; los códigos completos están en `datapackage.json` (`snis.procedencia`).

| Gestiones | Formulario | Variable del tablero | SOAPS | CIE-10 |
| --- | --- | --- | --- | --- |
| 2004 | 302 | 14 Número de personas mordidas por can sospechoso de rabia |  |  |
| 2005-2007 | 302 | 14 Número de personas mordidas por animal sospechoso de rabia |  |  |
| 2008-2009 | 302 | 14 No de personas mordidas por animal |  |  |
| 2010-2013 | 302 | Nº de personas expuestas al virus rábico(mordida, | 1.0.4 (2013) | A82 |
| 2014 | 302 | Nº de personas expuestas al virus rábico(mordida, | 2.0.0 (2014) | A82 W53 W54 |
| 2015 | 302a | Nº de personas expuestas al virus rábico | 3.0.1 (2016) | W54 W55 |
| 2016 | 302a | Nº de personas expuestas al virus rábico | 3.0.2 (2016) | W54 W55 |
| 2017 | 302a | Nº de personas expuestas al virus rábico | 4.0.0 (2018) | W54 W55 |
| 2018 | 302a | Nº de personas expuestas al virus rábico | 4.0.1 (2018) | W54 W55 |
| 2019-2020 | 302a | Nº de personas expuestas al virus rábico | 5.0.1 (2020) | W54 W55 |
| 2021 | 302a | Nº de personas expuestas al virus rábico | 6.0.0 (2021) | W54 W55 |
| 2022-2023 | 302a | Nº de personas expuestas al virus rábico | 6.0.1 (2022) | W54 W55 |
| 2024-2025 | 302a | 4. Nº de personas expuestas al virus rábico | 7.0.1 (2026) | W54 W55 |

[^datapackage]: Data Package de Personas expuestas al virus rábico (mordeduras) (`datapackage.json`).
[^snis-form-302]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302 (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2014_2.aspx).
[^snis-form-302a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx).
