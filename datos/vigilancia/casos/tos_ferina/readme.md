---
type: Dataset
title: "Tos ferina"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2001-2025. Fuente: SNIS, formularios 302, 302a."
resource: "/datos/vigilancia/casos/tos_ferina/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "inmunoprevenible"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/tos_ferina/datapackage.json"
    title: "Data Package de Tos ferina"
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
      es: "Tos ferina"
  coverage:
    temporal:
      start: "2001-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/tos_ferina/datapackage.json
      sha256: 5d16efba128aaa1b32428966fb998515231c9970893d6601e472da99e856f5cc
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/tos_ferina/datapackage.json
      sha256: 5d16efba128aaa1b32428966fb998515231c9970893d6601e472da99e856f5cc
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/tos_ferina/datos.parquet
      sha256: 6d72138f11f5327347f851e7dc1a04b29c753a328b732001cf3e5a32ed456b26
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 28917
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
      path: /datos/vigilancia/casos/tos_ferina_seccion_inmunoprevenibles/readme.md
---
# Tos ferina

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2001-2025. Fuente: SNIS, formularios 302, 302a.[^datapackage][^snis-form-302][^snis-form-302a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2001-2025 |
| Periodicidad | semanal |
| Municipios con registros | 116 |
| Desagregación | sexo, edad |
| Filas | 5.157 |

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2001-2003 | <1, 1-4, 5-14, 15-59 |
| 2004-2007 | <1, 1-4, 5-14 |
| 2008 | <1, 1-4, 5-9, 10-20 |
| 2009 | <1, 1-4, 5-9, 10-20, 21-59 |
| 2010 | <1, 1-4, 5-9, 21-59 |
| 2011-2014 | <1, 1-4, 5-9, 10-20, 21-59 |
| 2015 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59 |
| 2016 | <6m, 6-11m, 1-4, 5-9, 10-14, 40-49 |
| 2017 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 60+ |
| 2018 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 50-59, 60+ |
| 2019 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 60+ |
| 2020 | <6m, 6-11m, 1-4, 5-9, 50-59 |
| 2021 | <6m, 6-11m, 1-4, 5-9, 10-14, 20-39, 50-59, 60+ |
| 2022-2025 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2001 | 82 |
| 2002 | 132 |
| 2003 | 46 |
| 2004 | 72 |
| 2005 | 68 |
| 2006 | 119 |
| 2007 | 93 |
| 2008 | 66 |
| 2009 | 45 |
| 2010 | 33 |
| 2011 | 55 |
| 2012 | 45 |
| 2013 | 223 |
| 2014 | 283 |
| 2015 | 210 |
| 2016 | 132 |
| 2017 | 182 |
| 2018 | 274 |
| 2019 | 279 |
| 2020 | 39 |
| 2021 | 57 |
| 2022 | 688 |
| 2023 | 3.700 |
| 2024 | 368 |
| 2025 | 1.480 |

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
from 'datos/vigilancia/casos/tos_ferina/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(casos) as casos
from 'datos/vigilancia/casos/tos_ferina/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/tos_ferina/datos.parquet'
where gestion = 2025 group by all order by casos desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- Tos ferina (este dataset): 2001-2025, formulario 302, 302a.
- [Tos ferina (sección inmunoprevenibles, 2001-2003)](../../../vigilancia/casos/tos_ferina_seccion_inmunoprevenibles/readme.md): 2001-2003, formulario 302.

En 2001-2003 el formulario registra esta enfermedad en dos secciones, con cifras distintas: "Sospecha diagnóstica" y otra sección. No sabemos qué cuenta cada una. La de sospecha continúa desde 2004: para una serie larga, use esa. No las sume: un caso puede estar en ambas.

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador. Los códigos CIE-10 son las categorías de 3 caracteres de los diagnósticos que esas reglas cuentan; los códigos completos están en `datapackage.json` (`snis.procedencia`).

| Gestiones | Formulario | Variable del tablero | SOAPS | CIE-10 |
| --- | --- | --- | --- | --- |
| 2001-2003 | 302 | 20.- Tosferina | 1.0.4 (2013) | A36 A37 |
| 2004 | 302 | 3 Tos ferina | 1.0.4 (2013) | A36 A37 |
| 2005-2009 | 302 | 2 Tos ferina | 1.0.4 (2013) | A36 A37 |
| 2010-2013 | 302 | Tos ferina | 1.0.4 (2013) | A36 A37 |
| 2014 | 302 | Tos ferina | 2.0.0 (2014) | A36 A37 |
| 2015 | 302a | Tos ferina/Coqueluche | 3.0.1 (2016) | A37 |
| 2016 | 302a | Tos ferina/Coqueluche | 3.0.2 (2016) | A37 |
| 2017 | 302a | Tos ferina/Coqueluche | 4.0.0 (2018) | A37 |
| 2018 | 302a | Tos ferina/Coqueluche | 4.0.1 (2018) | A37 |
| 2019-2020 | 302a | Tos ferina/Coqueluche | 5.0.1 (2020) | A37 |
| 2021 | 302a | Tos ferina/Coqueluche | 6.0.0 (2021) | A37 |
| 2022-2023 | 302a | Tos ferina/Coqueluche | 6.0.1 (2022) | A37 |
| 2024 | 302a | Tos ferina/Coqueluche | 7.0.1 (2026) | A37 |
| 2025 | 302a | 03. Tos ferina/Coqueluche | 7.0.1 (2026) | A37 |

[^datapackage]: Data Package de Tos ferina (`datapackage.json`).
[^snis-form-302]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302 (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2014_2.aspx).
[^snis-form-302a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx).
