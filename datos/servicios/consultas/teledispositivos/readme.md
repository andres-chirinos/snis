---
type: Dataset
title: "Teledispositivos"
description: "Atenciones registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/consultas/teledispositivos/datos.parquet"
status: stable
tags:
  - "servicios"
  - "consultas"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/consultas/teledispositivos/datapackage.json"
    title: "Data Package de Teledispositivos"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Teledispositivos"
  coverage:
    temporal:
      start: "2024-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/consultas/teledispositivos/datapackage.json
      sha256: 4c69f0c9734c603ab305a4acf3b97fe46f83244314dc4581fcb4956102d3b65f
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/consultas/teledispositivos/datapackage.json
      sha256: 4c69f0c9734c603ab305a4acf3b97fe46f83244314dc4581fcb4956102d3b65f
      format: parquet
  distributions:
    - path: /datos/servicios/consultas/teledispositivos/datos.parquet
      sha256: aeb68a9209538fd2a056d1849667516a0260126544e87b011d8d5f331095485a
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 136609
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
# Teledispositivos

Atenciones registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2024-2025 |
| Periodicidad | mensual |
| Municipios con registros | 302 |
| Desagregación | dispositivo, sexo, edad |
| Filas | 49.027 |

Valores de `dispositivo` (dispositivo):

- colposcopio (2024-2025)
- ecógrafo (2024-2025)
- electrocardiógrafo (2024-2025)
- espirómetro (2024-2025)
- monitor de signos vitales (2024-2025)
- oftalmoscopio (2024-2025)
- otoscopio (2024-2025)

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2024-2025 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2024 | 77.702 |
| 2025 | 90.404 |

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
| `dispositivo` | string | Tipo de teledispositivo. |
| `sexo` | string | mujer u hombre. |
| `edad_desde` | number | Edad mínima de la banda, en años (6 meses = 0,5). |
| `edad_hasta` | number | Edad máxima de la banda, en años, sin incluir. Vacía si la banda no tiene límite. |
| `edad_grupo` | string | Banda de edad en texto corto: "<6m" (menos de 6 meses), "1-4", "60+". |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/consultas/teledispositivos/datos.parquet'
group by gestion order by gestion;

-- Por gestión y dispositivo
select gestion, dispositivo, sum(cantidad) as cantidad
from 'datos/servicios/consultas/teledispositivos/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/consultas/teledispositivos/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2024-2025 | 301a | Teledispositivos Ecografo; Teledispositivos Monitor de Signos Vitales; Teledispositivos Oftalmoscopio; Teledispositivos Otoscopio; Teledispositivos colposcopio; Teledispositivos electrocardiografo; Teledispositivos espirometro | 7.0.1 (2026) |

[^datapackage]: Data Package de Teledispositivos (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
