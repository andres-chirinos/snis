---
type: Dataset
title: "Chagas: positivos en el mes niños menores de 5 años"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2007. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/control_enfermedades/chagas_positivos_en_el_mes_ninos_menores_de_5_anos/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/chagas_positivos_en_el_mes_ninos_menores_de_5_anos/datapackage.json"
    title: "Data Package de Chagas: positivos en el mes niños menores de 5 años"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2007.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Chagas: positivos en el mes niños menores de 5 años"
  coverage:
    temporal:
      start: "2007-01-01"
      end: "2007-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/chagas_positivos_en_el_mes_ninos_menores_de_5_anos/datapackage.json
      sha256: 0731c74bf58db381585b5b47a274561547dcf0c8871ba7168c98c1de523199a5
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/chagas_positivos_en_el_mes_ninos_menores_de_5_anos/datapackage.json
      sha256: 0731c74bf58db381585b5b47a274561547dcf0c8871ba7168c98c1de523199a5
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/chagas_positivos_en_el_mes_ninos_menores_de_5_anos/datos.parquet
      sha256: 751020e74cc3a3f0f323b5c13ec84de578b1429931132a434394d5c4c61b929f
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 2282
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
# Chagas: positivos en el mes niños menores de 5 años

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2007. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2007 |
| Periodicidad | mensual |
| Municipios con registros | 33 |
| Desagregación |  |
| Filas | 67 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2007 | 412 |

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
from 'datos/servicios/control_enfermedades/chagas_positivos_en_el_mes_ninos_menores_de_5_anos/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/chagas_positivos_en_el_mes_ninos_menores_de_5_anos/datos.parquet'
where gestion = 2007 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2007 | 301 | Positivos en el mes niños menores de 5 años |  |

[^datapackage]: Data Package de Chagas: positivos en el mes niños menores de 5 años (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2007.aspx).
