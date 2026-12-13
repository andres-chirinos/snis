---
type: Dataset
title: "RN con corte tardío de cordón umbilical"
description: "Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2021-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/salud_materna_neonatal/rn_con_corte_tardio_de_cordon_umbilical/datos.parquet"
status: stable
tags:
  - "servicios"
  - "salud_materna_neonatal"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/salud_materna_neonatal/rn_con_corte_tardio_de_cordon_umbilical/datapackage.json"
    title: "Data Package de RN con corte tardío de cordón umbilical"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "RN con corte tardío de cordón umbilical"
  coverage:
    temporal:
      start: "2021-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/salud_materna_neonatal/rn_con_corte_tardio_de_cordon_umbilical/datapackage.json
      sha256: 8c566ad0e3bef5b9ac1f1eb540ab103326570bf9e1033752c8fb4c7dd4002ee4
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/salud_materna_neonatal/rn_con_corte_tardio_de_cordon_umbilical/datapackage.json
      sha256: 8c566ad0e3bef5b9ac1f1eb540ab103326570bf9e1033752c8fb4c7dd4002ee4
      format: parquet
  distributions:
    - path: /datos/servicios/salud_materna_neonatal/rn_con_corte_tardio_de_cordon_umbilical/datos.parquet
      sha256: 25cd4d528b6d47229d2c9d74b8f3afa7d249005e8d99a55a78118c8d798e39b9
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 58027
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
# RN con corte tardío de cordón umbilical

Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2021-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2021-2025 |
| Periodicidad | mensual |
| Municipios con registros | 341 |
| Desagregación | lugar |
| Filas | 22.314 |

Valores de `lugar` (lugar):

- domicilio (2021-2025)
- servicio (2021-2025)

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2021 | 22.875 |
| 2022 | 43.172 |
| 2023 | 57.059 |
| 2024 | 65.966 |
| 2025 | 72.354 |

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
from 'datos/servicios/salud_materna_neonatal/rn_con_corte_tardio_de_cordon_umbilical/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/salud_materna_neonatal/rn_con_corte_tardio_de_cordon_umbilical/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2021 | 301a | RN con corte tardío de Cordón Umbilical | 6.0.0 (2021) |
| 2022-2023 | 301a | RN con corte tardío de Cordón Umbilical | 6.0.1 (2022) |
| 2024-2025 | 301a | 18. RN con corte tardío de Cordón Umbilical | 7.0.1 (2026) |

[^datapackage]: Data Package de RN con corte tardío de cordón umbilical (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
