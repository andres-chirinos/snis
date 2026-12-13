---
type: Dataset
title: "Hantavirus (sección otras infecciones, 2001-2003)"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2001-2003. Fuente: SNIS, formularios 302."
resource: "/datos/vigilancia/casos/hantavirus_seccion_otras_infecciones/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "zoonosis"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/hantavirus_seccion_otras_infecciones/datapackage.json"
    title: "Data Package de Hantavirus (sección otras infecciones, 2001-2003)"
  - id: "snis-form-302"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2001.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Hantavirus (sección otras infecciones, 2001-2003)"
  coverage:
    temporal:
      start: "2001-01-01"
      end: "2003-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/hantavirus_seccion_otras_infecciones/datapackage.json
      sha256: c57fa0cdf8218e7e38651ac0840777b148f0241381d616e3e4e60b8afa137f4d
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/hantavirus_seccion_otras_infecciones/datapackage.json
      sha256: c57fa0cdf8218e7e38651ac0840777b148f0241381d616e3e4e60b8afa137f4d
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/hantavirus_seccion_otras_infecciones/datos.parquet
      sha256: 60b8fed71fba20bc7d4d3abef717290b19069fb589b0d536d4909f11c6796c39
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 2637
  lineage:
    - relation: prov:wasDerivedFrom
      path: /descarga/README.md
      title: "Descarga de tableros del SNIS"
    - relation: prov:wasGeneratedBy
      path: /construccion/README.md
      engine: duckdb
      job: construccion/p04_datasets.py
  relations:
    - predicate: dct:spatial
      ref: wd:Q750
    - predicate: dcat:theme
      ref: wd:Q12147
    - predicate: skos:related
      path: /referencias/municipios/readme.md
    - predicate: skos:related
      path: /datos/vigilancia/casos/hantavirus/readme.md
---
# Hantavirus (sección otras infecciones, 2001-2003)

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2001-2003. Fuente: SNIS, formularios 302.[^datapackage][^snis-form-302]

## Qué es

| | |
| --- | --- |
| Gestiones | 2001-2003 |
| Periodicidad | semanal |
| Municipios con registros | 7 |
| Desagregación | edad |
| Filas | 56 |

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2001 | <1, 1-4, 5-14, 15-59 |
| 2002 | <1, 1-4, 5-14, 15-59, 60+ |
| 2003 | 5-14, 15-59, 60+ |

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2001 | 68 |
| 2002 | 71 |
| 2003 | 28 |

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
| `edad_desde` | number | Edad mínima de la banda, en años (6 meses = 0,5). |
| `edad_hasta` | number | Edad máxima de la banda, en años, sin incluir. Vacía si la banda no tiene límite. |
| `edad_grupo` | string | Banda de edad en texto corto: "<6m" (menos de 6 meses), "1-4", "60+". |
| `casos` | integer | Número de casos en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(casos) as casos
from 'datos/vigilancia/casos/hantavirus_seccion_otras_infecciones/datos.parquet'
group by gestion order by gestion;

-- Por gestión y edad_grupo
select gestion, edad_grupo, sum(casos) as casos
from 'datos/vigilancia/casos/hantavirus_seccion_otras_infecciones/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/hantavirus_seccion_otras_infecciones/datos.parquet'
where gestion = 2003 group by all order by casos desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Enfermedad por hantavirus](../../../vigilancia/casos/hantavirus/readme.md): 2001-2025, formulario 302, 302a.
- Hantavirus (sección otras infecciones, 2001-2003) (este dataset): 2001-2003, formulario 302.

En 2001-2003 el formulario registra esta enfermedad en dos secciones, con cifras distintas: "Sospecha diagnóstica" y otra sección. No sabemos qué cuenta cada una. La de sospecha continúa desde 2004: para una serie larga, use esa. No las sume: un caso puede estar en ambas.

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2001-2003 | 302 | 58.- Enfermedad respiratoria Hanta (14*) |  |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- 302, 2001-2007: en las variables cuyas columnas "-M" siempre valen 0, "TOTAL-H" es igual a "TOTAL": "-H" contiene a ambos sexos. Esas variables no tienen sexo. En 2004 el grupo 09 (mortalidad) tampoco tiene sexo: hay 79 muertes maternas en "-H" y 94 en "-M".

[^datapackage]: Data Package de Hantavirus (sección otras infecciones, 2001-2003) (`datapackage.json`).
[^snis-form-302]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302 (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2001.aspx).
