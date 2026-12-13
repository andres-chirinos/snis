---
type: Dataset
title: "Personas que recibieron zinc"
description: "Atenciones registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/nutricion/zinc/datos.parquet"
status: stable
tags:
  - "servicios"
  - "nutricion"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/nutricion/zinc/datapackage.json"
    title: "Data Package de Personas que recibieron zinc"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Personas que recibieron zinc"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/nutricion/zinc/datapackage.json
      sha256: 862c51521a3359653a2fe155446123ec2a65fd271b4a51abd3844b4abdbb3a34
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/nutricion/zinc/datapackage.json
      sha256: 862c51521a3359653a2fe155446123ec2a65fd271b4a51abd3844b4abdbb3a34
      format: parquet
  distributions:
    - path: /datos/servicios/nutricion/zinc/datos.parquet
      sha256: 60711977b0a4ed2087695ba961a8f21cd59e99577aee98e3012d61db56b0f5d1
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 124796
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
# Personas que recibieron zinc

Atenciones registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | mensual |
| Municipios con registros | 342 |
| Desagregación | edad |
| Filas | 50.339 |

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2015-2025 | <1, 1 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 62.238 |
| 2016 | 55.923 |
| 2017 | 49.491 |
| 2018 | 42.050 |
| 2019 | 33.450 |
| 2020 | 20.823 |
| 2021 | 22.771 |
| 2022 | 26.115 |
| 2023 | 31.216 |
| 2024 | 27.734 |
| 2025 | 24.903 |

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
| `edad_desde` | number | Edad mínima de la banda, en años (6 meses = 0,5). |
| `edad_hasta` | number | Edad máxima de la banda, en años, sin incluir. Vacía si la banda no tiene límite. |
| `edad_grupo` | string | Banda de edad en texto corto: "<6m" (menos de 6 meses), "1-4", "60+". |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/nutricion/zinc/datos.parquet'
group by gestion order by gestion;

-- Por gestión y edad_grupo
select gestion, edad_grupo, sum(cantidad) as cantidad
from 'datos/servicios/nutricion/zinc/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/nutricion/zinc/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015 | 301a | Niñas(os) de 1 año con dosis completas de zinc (Talla Baja); Niñas(os) menores de 1 año con dosis completas de zinc (Talla Baja) | 3.0.1 (2016) |
| 2016 | 301a | Niñas(os) de 1 año con dosis completas de zinc (Talla Baja); Niñas(os) menores de 1 año con dosis completas de zinc (Talla Baja) | 3.0.2 (2016) |
| 2017 | 301a | Niñas(os) de 1 año con dosis completas de zinc (Talla Baja); Niñas(os) menores de 1 año con dosis completas de zinc (Talla Baja) | 4.0.0 (2018) |
| 2018 | 301a | Niñas(os) de 1 año con dosis completas de zinc (Talla Baja); Niñas(os) menores de 1 año con dosis completas de zinc (Talla Baja) | 4.0.1 (2018) |
| 2019-2020 | 301a | Niñas(os) de 1 año con dosis completas de zinc (Talla Baja); Niñas(os) menores de 1 año con dosis completas de zinc (Talla Baja) | 5.0.1 (2020) |
| 2021 | 301a | Niñas(os) de 1 año con dosis completas de zinc (Talla Baja); Niñas(os) menores de 1 año con dosis completas de zinc (Talla Baja) | 6.0.0 (2021) |
| 2022-2023 | 301a | Niñas(os) de 1 año con dosis completas de zinc (Talla Baja); Niñas(os) menores de 1 año con dosis completas de zinc (Talla Baja) | 6.0.1 (2022) |
| 2024-2025 | 301a | Niñas(os) de 1 año con dosis completas de zinc (Talla Baja); Niñas(os) menores de 1 año con dosis completas de zinc (Talla Baja) | 7.0.1 (2026) |

[^datapackage]: Data Package de Personas que recibieron zinc (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
