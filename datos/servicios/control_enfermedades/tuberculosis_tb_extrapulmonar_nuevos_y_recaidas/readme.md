---
type: Dataset
title: "Tuberculosis: TB extrapulmonar nuevos y recaidas"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/control_enfermedades/tuberculosis_tb_extrapulmonar_nuevos_y_recaidas/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/tuberculosis_tb_extrapulmonar_nuevos_y_recaidas/datapackage.json"
    title: "Data Package de Tuberculosis: TB extrapulmonar nuevos y recaidas"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Tuberculosis: TB extrapulmonar nuevos y recaidas"
  coverage:
    temporal:
      start: "2024-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/tuberculosis_tb_extrapulmonar_nuevos_y_recaidas/datapackage.json
      sha256: 278b90640bbd9307014229dd094a260eed622adf7f4af3251dd64fd0acaa561b
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/tuberculosis_tb_extrapulmonar_nuevos_y_recaidas/datapackage.json
      sha256: 278b90640bbd9307014229dd094a260eed622adf7f4af3251dd64fd0acaa561b
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/tuberculosis_tb_extrapulmonar_nuevos_y_recaidas/datos.parquet
      sha256: 8187cf84a14f87fbf2de4410bd1b232d8fd005ba31dc51f6690bb1ad32ae6bd4
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 7764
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
      path: /datos/servicios/control_enfermedades/tuberculosis_tb_extrapulmonar_nuevos/readme.md
---
# Tuberculosis: TB extrapulmonar nuevos y recaidas

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2024-2025 |
| Periodicidad | mensual |
| Municipios con registros | 193 |
| Desagregación | sexo |
| Filas | 1.329 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2024 | 1.860 |
| 2025 | 2.194 |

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
from 'datos/servicios/control_enfermedades/tuberculosis_tb_extrapulmonar_nuevos_y_recaidas/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/tuberculosis_tb_extrapulmonar_nuevos_y_recaidas/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/tuberculosis_tb_extrapulmonar_nuevos_y_recaidas/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Tuberculosis: TB extrapulmonar nuevos](../../../servicios/control_enfermedades/tuberculosis_tb_extrapulmonar_nuevos/readme.md): 2008-2023, formulario 301, 301a.
- Tuberculosis: TB extrapulmonar nuevos y recaidas (este dataset): 2024-2025, formulario 301a.

Hasta 2023 el formulario cuenta los casos nuevos de tuberculosis extrapulmonar; desde 2024, los nuevos y las recaídas. Consultarlos juntos como una serie supone que las recaídas no cambian la serie.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/control_enfermedades/tuberculosis_tb_extrapulmonar_nuevos/datos.parquet',
    'datos/servicios/control_enfermedades/tuberculosis_tb_extrapulmonar_nuevos_y_recaidas/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2024-2025 | 301a | N° de TB extrapulmonar nuevos y recaidas | 7.0.1 (2026) |

[^datapackage]: Data Package de Tuberculosis: TB extrapulmonar nuevos y recaidas (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
