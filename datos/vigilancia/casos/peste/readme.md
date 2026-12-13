---
type: Dataset
title: "Peste"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2008, 2010, 2012-2014, 2016, 2018-2019, 2024. Fuente: SNIS, formularios 302, 302a."
resource: "/datos/vigilancia/casos/peste/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "zoonosis"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/peste/datapackage.json"
    title: "Data Package de Peste"
  - id: "snis-form-302"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302"
  - id: "snis-form-302a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2024_302a.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Peste"
  coverage:
    temporal:
      start: "2008-01-01"
      end: "2024-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/peste/datapackage.json
      sha256: 048befb2da28fc4f7ed03b253912d9f675a80228ebd25f3863ec70f30e6743ed
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/peste/datapackage.json
      sha256: 048befb2da28fc4f7ed03b253912d9f675a80228ebd25f3863ec70f30e6743ed
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/peste/datos.parquet
      sha256: 7816149dfbfe04c98f1198b2dbe83370f0e65b3c9e78acae41736f7df60b4c21
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 2291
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
# Peste

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2008, 2010, 2012-2014, 2016, 2018-2019, 2024. Fuente: SNIS, formularios 302, 302a.[^datapackage][^snis-form-302][^snis-form-302a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2008, 2010, 2012-2014, 2016, 2018-2019, 2024 |
| Periodicidad | semanal |
| Municipios con registros | 7 |
| Desagregación | sexo, edad |
| Filas | 23 |

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2008 | <1, 1-4 |
| 2010 | 10-20 |
| 2012 | 21-59 |
| 2013 | <1 |
| 2014 | 10-20 |
| 2016 | 20-39, 40-49 |
| 2018 | 20-39, 60+ |
| 2019 | 1-4, 5-9 |
| 2024 | 20-39, 40-49 |

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2008 | 3 |
| 2010 | 3 |
| 2012 | 1 |
| 2013 | 3 |
| 2014 | 1 |
| 2016 | 2 |
| 2018 | 4 |
| 2019 | 4 |
| 2024 | 2 |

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
from 'datos/vigilancia/casos/peste/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(casos) as casos
from 'datos/vigilancia/casos/peste/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/peste/datos.parquet'
where gestion = 2024 group by all order by casos desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador. Los códigos CIE-10 son las categorías de 3 caracteres de los diagnósticos que esas reglas cuentan; los códigos completos están en `datapackage.json` (`snis.procedencia`).

| Gestiones | Formulario | Variable del tablero | SOAPS | CIE-10 |
| --- | --- | --- | --- | --- |
| 2008 | 302 | 9 Peste |  |  |
| 2010 | 302 | Peste | 1.0.4 (2013) | A20 |
| 2012-2013 | 302 | Peste | 1.0.4 (2013) | A20 |
| 2014 | 302 | Peste | 2.0.0 (2014) | A20 |
| 2016 | 302a | Peste | 3.0.2 (2016) | A20 |
| 2018 | 302a | Peste | 4.0.1 (2018) | A20 |
| 2019 | 302a | Peste | 5.0.1 (2020) | A20 |
| 2024 | 302a | Peste | 7.0.1 (2026) | A20 |

[^datapackage]: Data Package de Peste (`datapackage.json`).
[^snis-form-302]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302 (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2014_2.aspx).
[^snis-form-302a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2024_302a.aspx).
