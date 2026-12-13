---
type: Dataset
title: "Malaria: viviendas rociadas por agente comunario"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2005-2006. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/control_enfermedades/malaria_viviendas_rociadas_por_agente_comunario/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/malaria_viviendas_rociadas_por_agente_comunario/datapackage.json"
    title: "Data Package de Malaria: viviendas rociadas por agente comunario"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2007.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Malaria: viviendas rociadas por agente comunario"
  coverage:
    temporal:
      start: "2005-01-01"
      end: "2006-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/malaria_viviendas_rociadas_por_agente_comunario/datapackage.json
      sha256: a4dae67cba27789c79a9edbc202fcc29b56c5147de01b61a647559f646bbe08b
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/malaria_viviendas_rociadas_por_agente_comunario/datapackage.json
      sha256: a4dae67cba27789c79a9edbc202fcc29b56c5147de01b61a647559f646bbe08b
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/malaria_viviendas_rociadas_por_agente_comunario/datos.parquet
      sha256: d15a8d18b0447c53b51300673ea7fa9c32f1805657e12f28bba58b4571337ac0
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 2154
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
      path: /datos/servicios/control_enfermedades/malaria_viviendas_rociadas/readme.md
    - predicate: skos:related
      path: /datos/servicios/control_enfermedades/malaria_viviendas_rociadas_por_personal_de_salud/readme.md
---
# Malaria: viviendas rociadas por agente comunario

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2005-2006. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2005-2006 |
| Periodicidad | mensual |
| Municipios con registros | 38 |
| Desagregación |  |
| Filas | 57 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2005 | 1.381 |
| 2006 | 1.105 |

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
from 'datos/servicios/control_enfermedades/malaria_viviendas_rociadas_por_agente_comunario/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/malaria_viviendas_rociadas_por_agente_comunario/datos.parquet'
where gestion = 2006 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Malaria: viviendas rociadas](../../../servicios/control_enfermedades/malaria_viviendas_rociadas/readme.md): 2001-2003, formulario 301.
- Malaria: viviendas rociadas por agente comunario (este dataset): 2005-2006, formulario 301.
- [Malaria: viviendas rociadas por personal de salud](../../../servicios/control_enfermedades/malaria_viviendas_rociadas_por_personal_de_salud/readme.md): 2005-2006, formulario 301.

Las viviendas rociadas contra la malaria se cuentan en total (2001-2003) y por quién rocía (2005-2006). Consultarlos juntos como una serie supone que las dos categorías suman todas las viviendas rociadas.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/control_enfermedades/malaria_viviendas_rociadas/datos.parquet',
    'datos/servicios/control_enfermedades/malaria_viviendas_rociadas_por_agente_comunario/datos.parquet',
    'datos/servicios/control_enfermedades/malaria_viviendas_rociadas_por_personal_de_salud/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2005-2006 | 301 | Viviendas rociadas por agente comunario |  |

[^datapackage]: Data Package de Malaria: viviendas rociadas por agente comunario (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2007.aspx).
