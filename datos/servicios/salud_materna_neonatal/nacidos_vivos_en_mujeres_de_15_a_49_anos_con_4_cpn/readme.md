---
type: Dataset
title: "Nacidos vivos en mujeres de 15 a 49 años con 4 CPN"
description: "Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/salud_materna_neonatal/nacidos_vivos_en_mujeres_de_15_a_49_anos_con_4_cpn/datos.parquet"
status: stable
tags:
  - "servicios"
  - "salud_materna_neonatal"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/salud_materna_neonatal/nacidos_vivos_en_mujeres_de_15_a_49_anos_con_4_cpn/datapackage.json"
    title: "Data Package de Nacidos vivos en mujeres de 15 a 49 años con 4 CPN"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Nacidos vivos en mujeres de 15 a 49 años con 4 CPN"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/salud_materna_neonatal/nacidos_vivos_en_mujeres_de_15_a_49_anos_con_4_cpn/datapackage.json
      sha256: de6a47f444e8b1f3d43e49a4c064a94b929fa079c903cf35acf62c0f36e35311
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/salud_materna_neonatal/nacidos_vivos_en_mujeres_de_15_a_49_anos_con_4_cpn/datapackage.json
      sha256: de6a47f444e8b1f3d43e49a4c064a94b929fa079c903cf35acf62c0f36e35311
      format: parquet
  distributions:
    - path: /datos/servicios/salud_materna_neonatal/nacidos_vivos_en_mujeres_de_15_a_49_anos_con_4_cpn/datos.parquet
      sha256: 18009164d6f813bb40e7c3bde6b9070f487005b5af15120639578dacbc4a29bd
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 121581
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
# Nacidos vivos en mujeres de 15 a 49 años con 4 CPN

Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | mensual |
| Municipios con registros | 343 |
| Desagregación | lugar |
| Filas | 56.105 |

Valores de `lugar` (lugar):

- domicilio (2015-2025)
- servicio (2015-2025)

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 74.024 |
| 2016 | 82.409 |
| 2017 | 88.451 |
| 2018 | 89.414 |
| 2019 | 94.897 |
| 2020 | 89.774 |
| 2021 | 88.837 |
| 2022 | 87.304 |
| 2023 | 84.984 |
| 2024 | 85.888 |
| 2025 | 86.325 |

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
from 'datos/servicios/salud_materna_neonatal/nacidos_vivos_en_mujeres_de_15_a_49_anos_con_4_cpn/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/salud_materna_neonatal/nacidos_vivos_en_mujeres_de_15_a_49_anos_con_4_cpn/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015 | 301a | Nacidos vivos en mujeres de 15 a 49 años con 4 CPN | 3.0.1 (2016) |
| 2016 | 301a | Nacidos vivos en mujeres de 15 a 49 años con 4 CPN | 3.0.2 (2016) |
| 2017 | 301a | Nacidos vivos en mujeres de 15 a 49 años con 4 CPN | 4.0.0 (2018) |
| 2018 | 301a | Nacidos vivos en mujeres de 15 a 49 años con 4 CPN | 4.0.1 (2018) |
| 2019-2020 | 301a | Nacidos vivos en mujeres de 15 a 49 años con 4 CPN | 5.0.1 (2020) |
| 2021 | 301a | Nacidos vivos en mujeres de 15 a 49 años con 4 CPN | 6.0.0 (2021) |
| 2022-2023 | 301a | Nacidos vivos en mujeres de 15 a 49 años con 4 CPN | 6.0.1 (2022) |
| 2024-2025 | 301a | 2. Nacidos vivos en mujeres de 15 a 49 años con 4 CPN | 7.0.1 (2026) |

[^datapackage]: Data Package de Nacidos vivos en mujeres de 15 a 49 años con 4 CPN (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
