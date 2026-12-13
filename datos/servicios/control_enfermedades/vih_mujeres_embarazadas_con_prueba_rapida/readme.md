---
type: Dataset
title: "VIH: mujeres embarazadas con prueba rápida"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2010-2023. Fuente: SNIS, formularios 301, 301a."
resource: "/datos/servicios/control_enfermedades/vih_mujeres_embarazadas_con_prueba_rapida/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/vih_mujeres_embarazadas_con_prueba_rapida/datapackage.json"
    title: "Data Package de VIH: mujeres embarazadas con prueba rápida"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2023.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "VIH: mujeres embarazadas con prueba rápida"
  coverage:
    temporal:
      start: "2010-01-01"
      end: "2023-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/vih_mujeres_embarazadas_con_prueba_rapida/datapackage.json
      sha256: 3c5df7e90086122cb664dee23f6d5824e936aaf0c3ed3dc37854b7c38b59ff53
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/vih_mujeres_embarazadas_con_prueba_rapida/datapackage.json
      sha256: 3c5df7e90086122cb664dee23f6d5824e936aaf0c3ed3dc37854b7c38b59ff53
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/vih_mujeres_embarazadas_con_prueba_rapida/datos.parquet
      sha256: 8e8aeec6b0efb9b5b07387a3c249d753d378f8fc3ffbfead4212bdd9273d5370
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 90784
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
      path: /datos/servicios/control_enfermedades/mujeres_embarazadas_con_prueba_rapida_vih_1ra_prueba/readme.md
    - predicate: skos:related
      path: /datos/servicios/control_enfermedades/mujeres_embarazadas_con_prueba_rapida_vih_2da_prueba/readme.md
---
# VIH: mujeres embarazadas con prueba rápida

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2010-2023. Fuente: SNIS, formularios 301, 301a.[^datapackage][^snis-form-301][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2010-2023 |
| Periodicidad | mensual |
| Municipios con registros | 336 |
| Desagregación | sexo |
| Filas | 36.604 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2010 | 75.926 |
| 2011 | 109.961 |
| 2012 | 153.447 |
| 2013 | 190.984 |
| 2014 | 255.207 |
| 2015 | 250.235 |
| 2016 | 276.472 |
| 2017 | 292.404 |
| 2018 | 320.741 |
| 2019 | 310.962 |
| 2020 | 250.032 |
| 2021 | 255.832 |
| 2022 | 267.625 |
| 2023 | 270.446 |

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
| `sexo` | string | mujer u hombre. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/vih_mujeres_embarazadas_con_prueba_rapida/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/vih_mujeres_embarazadas_con_prueba_rapida/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/vih_mujeres_embarazadas_con_prueba_rapida/datos.parquet'
where gestion = 2023 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- VIH: mujeres embarazadas con prueba rápida (este dataset): 2010-2023, formulario 301, 301a.
- [Mujeres embarazadas con prueba rápida VIH (1ra prueba)](../../../servicios/control_enfermedades/mujeres_embarazadas_con_prueba_rapida_vih_1ra_prueba/readme.md): 2024-2025, formulario 301a.
- [Mujeres embarazadas con prueba rápida VIH (2da prueba)](../../../servicios/control_enfermedades/mujeres_embarazadas_con_prueba_rapida_vih_2da_prueba/readme.md): 2024-2025, formulario 301a.

Hasta 2023 el formulario cuenta embarazadas con prueba rápida de VIH; desde 2024, embarazadas con primera y con segunda prueba. Consultarlos juntos como una serie supone que la primera y la segunda prueba suman lo mismo que el total anterior; una mujer con las dos pruebas se cuenta dos veces.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/control_enfermedades/vih_mujeres_embarazadas_con_prueba_rapida/datos.parquet',
    'datos/servicios/control_enfermedades/mujeres_embarazadas_con_prueba_rapida_vih_1ra_prueba/datos.parquet',
    'datos/servicios/control_enfermedades/mujeres_embarazadas_con_prueba_rapida_vih_2da_prueba/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2010-2011 | 301 | N° de Mujeres Embarazadas con Prueba Rápida | 1.0.4 (2013) |
| 2012 | 301 | l 22.2 N° de Mujeres Embarazadas con Prueba Rápida | 1.0.4 (2013) |
| 2013 | 301 | N° de Mujeres Embarazadas con Prueba Rápida | 1.0.4 (2013) |
| 2014 | 301 | 22.2 N° de Mujeres Embarazadas con Prueba Rápida | 2.0.0 (2014) |
| 2015 | 301a | Total Nº de Mujeres Embarazadas con Prueba Rápida | 3.0.1 (2016) |
| 2016 | 301a | Nº de Mujeres Embarazadas con Prueba Rápida | 3.0.2 (2016) |
| 2017 | 301a | Nº de Mujeres Embarazadas con Prueba Rápida | 4.0.0 (2018) |
| 2018 | 301a | Nº de Mujeres Embarazadas con Prueba Rápida | 4.0.1 (2018) |
| 2019-2020 | 301a | Nº de Mujeres Embarazadas con Prueba Rápida | 5.0.1 (2020) |
| 2021 | 301a | Nº de Mujeres Embarazadas con Prueba Rápida | 6.0.0 (2021) |
| 2022-2023 | 301a | Nº de Mujeres Embarazadas con Prueba Rápida | 6.0.1 (2022) |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- Algunas variables no tienen columnas de detalle con valores, sólo el total: se publica el total, sin desagregación.

[^datapackage]: Data Package de VIH: mujeres embarazadas con prueba rápida (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2023.aspx).
