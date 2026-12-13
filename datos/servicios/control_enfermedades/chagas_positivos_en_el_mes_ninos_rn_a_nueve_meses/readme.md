---
type: Dataset
title: "Chagas: positivos en el mes niños RN a nueve meses"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2007. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/control_enfermedades/chagas_positivos_en_el_mes_ninos_rn_a_nueve_meses/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/chagas_positivos_en_el_mes_ninos_rn_a_nueve_meses/datapackage.json"
    title: "Data Package de Chagas: positivos en el mes niños RN a nueve meses"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2007.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Chagas: positivos en el mes niños RN a nueve meses"
  coverage:
    temporal:
      start: "2007-01-01"
      end: "2007-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/chagas_positivos_en_el_mes_ninos_rn_a_nueve_meses/datapackage.json
      sha256: 40aefb03080b8a9b4acda6c3bc0e4ba0050ebe5898cfd2e0518761d5357b3583
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/chagas_positivos_en_el_mes_ninos_rn_a_nueve_meses/datapackage.json
      sha256: 40aefb03080b8a9b4acda6c3bc0e4ba0050ebe5898cfd2e0518761d5357b3583
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/chagas_positivos_en_el_mes_ninos_rn_a_nueve_meses/datos.parquet
      sha256: a84a5f076b58a2f799d6c513c91e8e35707163e89fa8194a2558b28727f4e717
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 1611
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
# Chagas: positivos en el mes niños RN a nueve meses

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2007. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2007 |
| Periodicidad | mensual |
| Municipios con registros | 16 |
| Desagregación |  |
| Filas | 23 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2007 | 34 |

## Cómo utilizar

Cada fila da el número de cantidad de un periodo, un municipio y una población. Para obtener un total, sume las filas: el dataset no tiene filas de total. Una combinación sin fila significa que no hubo registros. Las convenciones de tiempo, territorio y población están en el [catálogo](../../../README.md#cómo-leer-los-datos).

| Columna | Tipo | Descripción |
| --- | --- | --- |
| `gestion` | integer | Año calendario (gestión) del registro. |
| `mes` | integer | Mes, de 1 a 12. |
| `fecha_inicio` | date | Primer día de la semana o del mes. |
| `departamento` | string | Nombre del departamento. |
| `municipio` | string | Nombre del municipio. |
| `municipio_codigo` | string | Código del municipio, 6 dígitos: departamento (2), provincia (2) y municipio (2). |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/chagas_positivos_en_el_mes_ninos_rn_a_nueve_meses/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/chagas_positivos_en_el_mes_ninos_rn_a_nueve_meses/datos.parquet'
where gestion = 2007 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2007 | 301 | Positivos en el mes niños RN a nueve meses |  |

[^datapackage]: Data Package de Chagas: positivos en el mes niños RN a nueve meses (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2007.aspx).
