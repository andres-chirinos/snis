---
type: Dataset
title: "Cirugia bucal menor"
description: "Atenciones registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2010-2025. Fuente: SNIS, formularios 301, 301a."
resource: "/datos/servicios/odontologia/cirugia_bucal_menor/datos.parquet"
status: stable
tags:
  - "servicios"
  - "odontologia"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/odontologia/cirugia_bucal_menor/datapackage.json"
    title: "Data Package de Cirugia bucal menor"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Cirugia bucal menor"
  coverage:
    temporal:
      start: "2010-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/odontologia/cirugia_bucal_menor/datapackage.json
      sha256: 0693c50176fceedd33c06c8a2c436f139cc3085eab9adb437d82cc9f0a83e936
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/odontologia/cirugia_bucal_menor/datapackage.json
      sha256: 0693c50176fceedd33c06c8a2c436f139cc3085eab9adb437d82cc9f0a83e936
      format: parquet
  distributions:
    - path: /datos/servicios/odontologia/cirugia_bucal_menor/datos.parquet
      sha256: a66eb05540ed2b2f277229e63ab5a2c80dc0022ac8f9dd1e4ad31cef51fcf7fa
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 956100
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
# Cirugia bucal menor

Atenciones registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2010-2025. Fuente: SNIS, formularios 301, 301a.[^datapackage][^snis-form-301][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2010-2025 |
| Periodicidad | mensual |
| Municipios con registros | 343 |
| Desagregación | sexo, edad |
| Filas | 372.636 |

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2015-2025 | <5, 5-13, 14-19, 20-59, 60+ |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2010 | 293.671 |
| 2011 | 331.590 |
| 2012 | 350.176 |
| 2013 | 385.387 |
| 2014 | 365.952 |
| 2015 | 274.118 |
| 2016 | 357.956 |
| 2017 | 375.299 |
| 2018 | 449.715 |
| 2019 | 522.318 |
| 2020 | 356.682 |
| 2021 | 420.092 |
| 2022 | 504.137 |
| 2023 | 598.399 |
| 2024 | 595.746 |
| 2025 | 558.321 |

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
| `edad_desde` | number | Edad mínima de la banda, en años (6 meses = 0,5). |
| `edad_hasta` | number | Edad máxima de la banda, en años, sin incluir. Vacía si la banda no tiene límite. |
| `edad_grupo` | string | Banda de edad en texto corto: "<6m" (menos de 6 meses), "1-4", "60+". |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/odontologia/cirugia_bucal_menor/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/odontologia/cirugia_bucal_menor/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/odontologia/cirugia_bucal_menor/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2010-2013 | 301 | Cirugia bucal menor | 1.0.4 (2013) |
| 2014 | 301 | 3.6 Cirugia bucal menor | 2.0.0 (2014) |
| 2015 | 301a | Cirugia Bucal menor | 3.0.1 (2016) |
| 2016 | 301a | Cirugia Bucal menor | 3.0.2 (2016) |
| 2017 | 301a | Cirugia Bucal menor | 4.0.0 (2018) |
| 2018 | 301a | Cirugia Bucal menor | 4.0.1 (2018) |
| 2019-2020 | 301a | Cirugia Bucal menor | 5.0.1 (2020) |
| 2021 | 301a | Cirugia Bucal menor | 6.0.0 (2021) |
| 2022-2023 | 301a | Cirugia Bucal menor | 6.0.1 (2022) |
| 2024-2025 | 301a | Cirugia Bucal menor | 7.0.1 (2026) |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- Algunas variables no tienen columnas de detalle con valores, sólo el total: se publica el total, sin desagregación.

[^datapackage]: Data Package de Cirugia bucal menor (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
