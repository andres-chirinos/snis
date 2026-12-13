---
type: Dataset
title: "Anestesias generales y regionales"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2008-2014. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/cirugia/anestesias_generales_y_regionales/datos.parquet"
status: stable
tags:
  - "servicios"
  - "cirugia"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/cirugia/anestesias_generales_y_regionales/datapackage.json"
    title: "Data Package de Anestesias generales y regionales"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Anestesias generales y regionales"
  coverage:
    temporal:
      start: "2008-01-01"
      end: "2014-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/cirugia/anestesias_generales_y_regionales/datapackage.json
      sha256: bbe0d0e705deaa767d7319d59d5bf603850adc4543763ee50ff5b1465bf877b2
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/cirugia/anestesias_generales_y_regionales/datapackage.json
      sha256: bbe0d0e705deaa767d7319d59d5bf603850adc4543763ee50ff5b1465bf877b2
      format: parquet
  distributions:
    - path: /datos/servicios/cirugia/anestesias_generales_y_regionales/datos.parquet
      sha256: 81e0673786e9a6af249b24e0a57fa3d149dbd70832af867810234fee1afc11f1
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 28252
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
      path: /datos/servicios/cirugia/anestesias_generales_locales_o_regionales/readme.md
    - predicate: skos:related
      path: /datos/servicios/cirugia/anestesias_generales/readme.md
    - predicate: skos:related
      path: /datos/servicios/cirugia/anestesias_regionales/readme.md
---
# Anestesias generales y regionales

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2008-2014. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2008-2014 |
| Periodicidad | mensual |
| Municipios con registros | 156 |
| Desagregación | sexo |
| Filas | 10.888 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2008 | 190.714 |
| 2009 | 201.857 |
| 2010 | 198.104 |
| 2011 | 212.016 |
| 2012 | 211.824 |
| 2013 | 236.770 |
| 2014 | 201.515 |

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
from 'datos/servicios/cirugia/anestesias_generales_y_regionales/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/cirugia/anestesias_generales_y_regionales/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/cirugia/anestesias_generales_y_regionales/datos.parquet'
where gestion = 2014 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Anestesias generales, locales o regionales](../../../servicios/cirugia/anestesias_generales_locales_o_regionales/readme.md): 2001-2007, formulario 301.
- Anestesias generales y regionales (este dataset): 2008-2014, formulario 301.
- [Anestesias generales](../../../servicios/cirugia/anestesias_generales/readme.md): 2015-2025, formulario 301b.
- [Anestesias regionales](../../../servicios/cirugia/anestesias_regionales/readme.md): 2015-2025, formulario 301b.

El formulario 301 cuenta juntas las anestesias generales, locales o regionales (2001-2007) y después las generales y regionales (2008-2014); desde 2015 el 301b cuenta por separado las generales y las regionales, y las locales están en otro dataset. Consultarlos juntos como una serie supone que las categorías de cada periodo cuentan lo mismo; antes de 2008 incluyen las locales.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/cirugia/anestesias_generales_locales_o_regionales/datos.parquet',
    'datos/servicios/cirugia/anestesias_generales_y_regionales/datos.parquet',
    'datos/servicios/cirugia/anestesias_generales/datos.parquet',
    'datos/servicios/cirugia/anestesias_regionales/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2008-2013 | 301 | Anestesias generales y regionales | 1.0.4 (2013) |
| 2014 | 301 | 15.2 Anestesias generales y regionales | 2.0.0 (2014) |

[^datapackage]: Data Package de Anestesias generales y regionales (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
