---
type: Dataset
title: "Intoxicación por alimentos (brotes)"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2001-2003. Fuente: SNIS, formularios 302."
resource: "/datos/vigilancia/casos/intoxicacion_alimentos_brotes/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "intoxicación"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/intoxicacion_alimentos_brotes/datapackage.json"
    title: "Data Package de Intoxicación por alimentos (brotes)"
  - id: "snis-form-302"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2001.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Intoxicación por alimentos (brotes)"
  coverage:
    temporal:
      start: "2001-01-01"
      end: "2003-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/intoxicacion_alimentos_brotes/datapackage.json
      sha256: a83a65268fed0daed32a60ad1061337c2d63e11d66b44bbc4ca19b4803a3351a
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/intoxicacion_alimentos_brotes/datapackage.json
      sha256: a83a65268fed0daed32a60ad1061337c2d63e11d66b44bbc4ca19b4803a3351a
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/intoxicacion_alimentos_brotes/datos.parquet
      sha256: 3804126c842a63da793ad75c616a34cc35d1501b49e6c3a69526cd1ee37e655c
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 12045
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
---
# Intoxicación por alimentos (brotes)

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2001-2003. Fuente: SNIS, formularios 302.[^datapackage][^snis-form-302]

## Qué es

| | |
| --- | --- |
| Gestiones | 2001-2003 |
| Periodicidad | semanal |
| Municipios con registros | 200 |
| Desagregación |  |
| Filas | 2.829 |

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2001 | 1.867 |
| 2002 | 2.883 |
| 2003 | 3.033 |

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
| `casos` | integer | Número de casos en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(casos) as casos
from 'datos/vigilancia/casos/intoxicacion_alimentos_brotes/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/intoxicacion_alimentos_brotes/datos.parquet'
where gestion = 2003 group by all order by casos desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2001-2003 | 302 | 87.- Alimentos (brotes) |  |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- 302, grupo 13 (intoxicaciones), 2001-2003: la variable tiene una sola columna, "TOTAL-M". Se publica sin sexo, como total. Evidencia: la magnitud es la de un total de ambos sexos. Organofosforados suma de 1.700 a 2.208 por gestión en 2001-2003, y plaguicidas, sin sexo, suma 2.170 en 2004 y 2.077 en 2005.

[^datapackage]: Data Package de Intoxicación por alimentos (brotes) (`datapackage.json`).
[^snis-form-302]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302 (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2001.aspx).
