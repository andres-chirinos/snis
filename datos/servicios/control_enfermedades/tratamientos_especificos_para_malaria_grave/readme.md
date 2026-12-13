---
type: Dataset
title: "Tratamientos específicos para malaria grave"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/control_enfermedades/tratamientos_especificos_para_malaria_grave/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/tratamientos_especificos_para_malaria_grave/datapackage.json"
    title: "Data Package de Tratamientos específicos para malaria grave"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Tratamientos específicos para malaria grave"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/tratamientos_especificos_para_malaria_grave/datapackage.json
      sha256: a53d6c73aa6dc146bb803d1939175ed8005f29fcaf118918d7d0eeaf76083701
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/tratamientos_especificos_para_malaria_grave/datapackage.json
      sha256: a53d6c73aa6dc146bb803d1939175ed8005f29fcaf118918d7d0eeaf76083701
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/tratamientos_especificos_para_malaria_grave/datos.parquet
      sha256: 47f96a75f7ea08bc6618de052578fb86d7057ca18d8110ed6867fa010a2294b8
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 3830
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
# Tratamientos específicos para malaria grave

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | mensual |
| Municipios con registros | 35 |
| Desagregación | sexo, especie |
| Filas | 238 |

Valores de `especie` (especie):

- P. falciparum (2015-2025)
- P. vivax (2015-2019, 2021-2025)

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 395 |
| 2016 | 151 |
| 2017 | 242 |
| 2018 | 238 |
| 2019 | 29 |
| 2020 | 31 |
| 2021 | 4 |
| 2022 | 77 |
| 2023 | 12 |
| 2024 | 31 |
| 2025 | 45 |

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
| `especie` | string | Especie de Plasmodium. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/tratamientos_especificos_para_malaria_grave/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/tratamientos_especificos_para_malaria_grave/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/tratamientos_especificos_para_malaria_grave/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015 | 301a | Total Tratamientos específicos para malaria grave | 3.0.1 (2016) |
| 2016 | 301a | Tratamientos específicos para malaria grave | 3.0.2 (2016) |
| 2017 | 301a | Tratamientos específicos para malaria grave | 4.0.0 (2018) |
| 2018 | 301a | Tratamientos específicos para malaria grave | 4.0.1 (2018) |
| 2019-2020 | 301a | Tratamientos específicos para malaria grave | 5.0.1 (2020) |
| 2021 | 301a | Tratamientos específicos para malaria grave | 6.0.0 (2021) |
| 2022-2023 | 301a | Tratamientos específicos para malaria grave | 6.0.1 (2022) |
| 2024-2025 | 301a | Tratamientos específicos para malaria grave | 7.0.1 (2026) |

[^datapackage]: Data Package de Tratamientos específicos para malaria grave (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
