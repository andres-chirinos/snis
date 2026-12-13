---
type: Dataset
title: "RN con alojamiento conjunto"
description: "Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/salud_materna_neonatal/rn_con_alojamiento_conjunto/datos.parquet"
status: stable
tags:
  - "servicios"
  - "salud_materna_neonatal"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/salud_materna_neonatal/rn_con_alojamiento_conjunto/datapackage.json"
    title: "Data Package de RN con alojamiento conjunto"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "RN con alojamiento conjunto"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/salud_materna_neonatal/rn_con_alojamiento_conjunto/datapackage.json
      sha256: 30d13908ce7dba06b60bf776e9d24b4a2e10de2882630e0c819cd0d460e79932
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/salud_materna_neonatal/rn_con_alojamiento_conjunto/datapackage.json
      sha256: 30d13908ce7dba06b60bf776e9d24b4a2e10de2882630e0c819cd0d460e79932
      format: parquet
  distributions:
    - path: /datos/servicios/salud_materna_neonatal/rn_con_alojamiento_conjunto/datos.parquet
      sha256: cae27cb3f1291761db299b49da8ec2f61e3d10f5399d3a96b8e97ee4c3aa5059
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 74259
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
# RN con alojamiento conjunto

Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | mensual |
| Municipios con registros | 341 |
| Desagregación | lugar |
| Filas | 27.837 |

Valores de `lugar` (lugar):

- servicio (2015-2025)
- domicilio (2024-2025)

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 109.864 |
| 2016 | 133.253 |
| 2017 | 132.297 |
| 2018 | 124.414 |
| 2019 | 125.334 |
| 2020 | 114.070 |
| 2021 | 113.782 |
| 2022 | 116.727 |
| 2023 | 116.981 |
| 2024 | 120.404 |
| 2025 | 120.529 |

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
| `lugar` | string | Dónde ocurrió la atención o el evento: dentro o fuera del establecimiento; servicio o domicilio. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/salud_materna_neonatal/rn_con_alojamiento_conjunto/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/salud_materna_neonatal/rn_con_alojamiento_conjunto/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015 | 301a | RN con alojamiento conjunto | 3.0.1 (2016) |
| 2016 | 301a | RN con alojamiento conjunto | 3.0.2 (2016) |
| 2017 | 301a | RN con alojamiento conjunto | 4.0.0 (2018) |
| 2018 | 301a | RN con alojamiento conjunto | 4.0.1 (2018) |
| 2019-2020 | 301a | RN con alojamiento conjunto | 5.0.1 (2020) |
| 2021 | 301a | RN con alojamiento conjunto | 6.0.0 (2021) |
| 2022-2023 | 301a | RN con alojamiento conjunto | 6.0.1 (2022) |
| 2024-2025 | 301a | 19. RN con alojamiento conjunto | 7.0.1 (2026) |

[^datapackage]: Data Package de RN con alojamiento conjunto (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
