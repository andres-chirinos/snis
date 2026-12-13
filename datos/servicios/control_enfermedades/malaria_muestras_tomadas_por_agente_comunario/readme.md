---
type: Dataset
title: "Malaria: muestras tomadas por agente comunario"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2005-2006. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/control_enfermedades/malaria_muestras_tomadas_por_agente_comunario/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/malaria_muestras_tomadas_por_agente_comunario/datapackage.json"
    title: "Data Package de Malaria: muestras tomadas por agente comunario"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2007.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Malaria: muestras tomadas por agente comunario"
  coverage:
    temporal:
      start: "2005-01-01"
      end: "2006-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/malaria_muestras_tomadas_por_agente_comunario/datapackage.json
      sha256: 2ab7fa591d7d4939092370e3b79049ce8893c524416a7b35487a3edc903a465b
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/malaria_muestras_tomadas_por_agente_comunario/datapackage.json
      sha256: 2ab7fa591d7d4939092370e3b79049ce8893c524416a7b35487a3edc903a465b
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/malaria_muestras_tomadas_por_agente_comunario/datos.parquet
      sha256: a86b4546a5a3ee1388a70c195e6f4c73e7d8789137663e0e7d1ad783be35c34c
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 4036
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
    - predicate: skos:related
      path: /datos/servicios/control_enfermedades/malaria_muestras_tomadas_por_personal_de_salud/readme.md
    - predicate: skos:related
      path: /datos/servicios/control_enfermedades/malaria_muestras_hematicas_tomadas/readme.md
---
# Malaria: muestras tomadas por agente comunario

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2005-2006. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2005-2006 |
| Periodicidad | mensual |
| Municipios con registros | 65 |
| Desagregación |  |
| Filas | 427 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2005 | 5.631 |
| 2006 | 6.183 |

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
from 'datos/servicios/control_enfermedades/malaria_muestras_tomadas_por_agente_comunario/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/malaria_muestras_tomadas_por_agente_comunario/datos.parquet'
where gestion = 2006 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- Malaria: muestras tomadas por agente comunario (este dataset): 2005-2006, formulario 301.
- [Malaria: muestras tomadas por personal de salud](../../../servicios/control_enfermedades/malaria_muestras_tomadas_por_personal_de_salud/readme.md): 2005-2006, formulario 301.
- [Malaria: muestras hemáticas tomadas](../../../servicios/control_enfermedades/malaria_muestras_hematicas_tomadas/readme.md): 2007-2014, formulario 301.

Las muestras de malaria se cuentan por quién las toma (2005-2006) y después en total (2007-2014). Consultarlos juntos como una serie supone que las dos categorías de 2005-2006 suman todas las muestras.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/control_enfermedades/malaria_muestras_tomadas_por_agente_comunario/datos.parquet',
    'datos/servicios/control_enfermedades/malaria_muestras_tomadas_por_personal_de_salud/datos.parquet',
    'datos/servicios/control_enfermedades/malaria_muestras_hematicas_tomadas/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2005-2006 | 301 | Muestras tomadas por agente comunario |  |

[^datapackage]: Data Package de Malaria: muestras tomadas por agente comunario (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2007.aspx).
