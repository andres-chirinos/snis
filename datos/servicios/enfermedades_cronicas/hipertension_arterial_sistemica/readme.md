---
type: Dataset
title: "Hipertensión arterial sistémica en mayores de 5 años"
description: "Atenciones registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2010-2014. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/enfermedades_cronicas/hipertension_arterial_sistemica/datos.parquet"
status: stable
tags:
  - "servicios"
  - "enfermedades_cronicas"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/enfermedades_cronicas/hipertension_arterial_sistemica/datapackage.json"
    title: "Data Package de Hipertensión arterial sistémica en mayores de 5 años"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Hipertensión arterial sistémica en mayores de 5 años"
  coverage:
    temporal:
      start: "2010-01-01"
      end: "2014-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/enfermedades_cronicas/hipertension_arterial_sistemica/datapackage.json
      sha256: c8b84cf175ede9b5e28937d873bcd65d730c0c1d8fff4436a3ac0bceab4315cb
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/enfermedades_cronicas/hipertension_arterial_sistemica/datapackage.json
      sha256: c8b84cf175ede9b5e28937d873bcd65d730c0c1d8fff4436a3ac0bceab4315cb
      format: parquet
  distributions:
    - path: /datos/servicios/enfermedades_cronicas/hipertension_arterial_sistemica/datos.parquet
      sha256: c97380ba9c0d53436f2f7cb7b0e657577f4363bc5315d9d5c59cc9e3c9cfb2c1
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 56638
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
# Hipertensión arterial sistémica en mayores de 5 años

Atenciones registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2010-2014. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2010-2014 |
| Periodicidad | mensual |
| Municipios con registros | 329 |
| Desagregación | sexo, edad |
| Filas | 18.792 |

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2010-2014 | 5+ |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2010 | 102.109 |
| 2011 | 127.890 |
| 2012 | 128.107 |
| 2013 | 144.014 |
| 2014 | 141.865 |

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
| `edad_grupo` | string | Banda de edad en texto corto: "<6m" (menos de 6 meses), "1-4", "60+". |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/enfermedades_cronicas/hipertension_arterial_sistemica/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/enfermedades_cronicas/hipertension_arterial_sistemica/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/enfermedades_cronicas/hipertension_arterial_sistemica/datos.parquet'
where gestion = 2014 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador. Los códigos CIE-10 son las categorías de 3 caracteres de los diagnósticos que esas reglas cuentan; los códigos completos están en `datapackage.json` (`snis.procedencia`).

| Gestiones | Formulario | Variable del tablero | SOAPS | CIE-10 |
| --- | --- | --- | --- | --- |
| 2010-2011 | 301 | Hipertensión Arterial Sistémica en mayores de 5 años | 1.0.4 (2013) | I10 |
| 2012 | 301 | l 16.6 Hipertensión Arterial Sistémica en mayores de 5 años | 1.0.4 (2013) | I10 |
| 2013 | 301 | Hipertensión Arterial Sistémica en mayores de 5 años | 1.0.4 (2013) | I10 |
| 2014 | 301 | 16.6 Hipertensión Arterial Sistémica en mayores de 5 años | 2.0.0 (2014) | I10 |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- Algunas variables no tienen columnas de detalle con valores, sólo el total: se publica el total, sin desagregación.

[^datapackage]: Data Package de Hipertensión arterial sistémica en mayores de 5 años (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
