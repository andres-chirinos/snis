---
type: Dataset
title: "Auditorias internas de servicio en aplicación de la norma técnica"
description: "Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301b."
resource: "/datos/servicios/gestion_comunidad/auditorias_internas_de_servicio_en_aplicacion_de_la_norma_te/datos.parquet"
status: stable
tags:
  - "servicios"
  - "gestion_comunidad"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/gestion_comunidad/auditorias_internas_de_servicio_en_aplicacion_de_la_norma_te/datapackage.json"
    title: "Data Package de Auditorias internas de servicio en aplicación de la norma técnica"
  - id: "snis-form-301b"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301b_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301b"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Auditorias internas de servicio en aplicación de la norma técnica"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/gestion_comunidad/auditorias_internas_de_servicio_en_aplicacion_de_la_norma_te/datapackage.json
      sha256: 38197555080396c7fb2749e3b46a8eb4716c6070ed08efbfd268f30306a04e86
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/gestion_comunidad/auditorias_internas_de_servicio_en_aplicacion_de_la_norma_te/datapackage.json
      sha256: 38197555080396c7fb2749e3b46a8eb4716c6070ed08efbfd268f30306a04e86
      format: parquet
  distributions:
    - path: /datos/servicios/gestion_comunidad/auditorias_internas_de_servicio_en_aplicacion_de_la_norma_te/datos.parquet
      sha256: c20f06937500958714a163645dce0c63654e94bfc9cb7df38bb5206fd90003c4
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 7851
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
# Auditorias internas de servicio en aplicación de la norma técnica

Actividades registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301b.[^datapackage][^snis-form-301b]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | mensual |
| Municipios con registros | 56 |
| Desagregación |  |
| Filas | 1.901 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 448 |
| 2016 | 598 |
| 2017 | 725 |
| 2018 | 699 |
| 2019 | 652 |
| 2020 | 370 |
| 2021 | 1.879 |
| 2022 | 2.928 |
| 2023 | 2.837 |
| 2024 | 2.872 |
| 2025 | 2.753 |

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
from 'datos/servicios/gestion_comunidad/auditorias_internas_de_servicio_en_aplicacion_de_la_norma_te/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/gestion_comunidad/auditorias_internas_de_servicio_en_aplicacion_de_la_norma_te/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015-2023 | 301b | Nº de auditorias Internas de Servicio en Aplicación de la Norma Técnica |  |
| 2024-2025 | 301b | No. de auditorias Internas de Servicio en Aplicación de la Norma Técnica |  |

[^datapackage]: Data Package de Auditorias internas de servicio en aplicación de la norma técnica (`datapackage.json`).
[^snis-form-301b]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301b (https://estadisticas.minsalud.gob.bo/Reportes/Form_301b_2025.aspx).
