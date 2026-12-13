---
type: Dataset
title: "Muerte en menores de 1 año"
description: "Muertes por esta causa en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2004-2014. Fuente: SNIS, formularios 302."
resource: "/datos/vigilancia/defunciones/muerte_menor_1/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "defunciones"
  - "perinatal e infantil"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/defunciones/muerte_menor_1/datapackage.json"
    title: "Data Package de Muerte en menores de 1 año"
  - id: "snis-form-302"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Muerte en menores de 1 año"
  coverage:
    temporal:
      start: "2004-01-01"
      end: "2014-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/defunciones/muerte_menor_1/datapackage.json
      sha256: c72e101480837ea717882960587ba57bcf2bbde5bf95fa3b02262b367eb8932f
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/defunciones/muerte_menor_1/datapackage.json
      sha256: c72e101480837ea717882960587ba57bcf2bbde5bf95fa3b02262b367eb8932f
      format: parquet
  distributions:
    - path: /datos/vigilancia/defunciones/muerte_menor_1/datos.parquet
      sha256: b61507050e4794e99d98f4f1dd9fdeee14aa0a2cb5c6681ee1c164e17577c583
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 40276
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
# Muerte en menores de 1 año

Muertes por esta causa en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2004-2014. Fuente: SNIS, formularios 302.[^datapackage][^snis-form-302]

## Qué es

| | |
| --- | --- |
| Gestiones | 2004-2014 |
| Periodicidad | semanal |
| Municipios con registros | 315 |
| Desagregación | sexo, lugar |
| Filas | 11.726 |

Valores de `lugar` (lugar):

- dentro (2005-2014)
- fuera (2005-2014)

Total por gestión:

| Gestión | Defunciones |
| ---: | ---: |
| 2004 | 1.200 |
| 2005 | 1.718 |
| 2006 | 1.547 |
| 2007 | 1.541 |
| 2008 | 1.630 |
| 2009 | 1.583 |
| 2010 | 1.755 |
| 2011 | 1.789 |
| 2012 | 1.849 |
| 2013 | 1.862 |
| 2014 | 1.360 |

## Cómo utilizar

Cada fila da el número de defunciones de un periodo, un municipio y una población. Para obtener un total, sume las filas: el dataset no tiene filas de total. Una combinación sin fila significa que no hubo registros. Las convenciones de tiempo, territorio y población están en el [catálogo](../../../README.md#cómo-leer-los-datos).

| Columna | Tipo | Descripción |
| --- | --- | --- |
| `gestion` | integer | Año calendario (gestión) del registro. |
| `semana` | integer | Semana epidemiológica, de 1 a 53. Va de domingo a sábado. |
| `fecha_inicio` | date | Primer día de la semana o del mes. |
| `departamento` | string | Nombre del departamento. |
| `municipio` | string | Nombre del municipio. |
| `municipio_codigo` | string | Código del municipio, 6 dígitos: departamento (2), provincia (2) y municipio (2). |
| `sexo` | string | mujer u hombre. |
| `lugar` | string | Dónde ocurrió la atención o el evento: dentro o fuera del establecimiento; servicio o domicilio. |
| `defunciones` | integer | Número de defunciones en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(defunciones) as defunciones
from 'datos/vigilancia/defunciones/muerte_menor_1/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(defunciones) as defunciones
from 'datos/vigilancia/defunciones/muerte_menor_1/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(defunciones) as defunciones
from 'datos/vigilancia/defunciones/muerte_menor_1/datos.parquet'
where gestion = 2014 group by all order by defunciones desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2004 | 302 | 39 Muerte menor de 1 año |  |
| 2005-2007 | 302 | 40 Muerte menor de 1 año | 1.0.4 (2013) |
| 2008-2009 | 302 | 39 Muerte menor de 1 año | 1.0.4 (2013) |
| 2010-2013 | 302 | Muerte menor de 1 año | 1.0.4 (2013) |
| 2014 | 302 | Muerte menor de 1 año | 2.0.0 (2014) |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- 302, 2001-2007: en las variables cuyas columnas "-M" siempre valen 0, "TOTAL-H" es igual a "TOTAL": "-H" contiene a ambos sexos. Esas variables no tienen sexo. En 2004 el grupo 09 (mortalidad) tampoco tiene sexo: hay 79 muertes maternas en "-H" y 94 en "-M".

[^datapackage]: Data Package de Muerte en menores de 1 año (`datapackage.json`).
[^snis-form-302]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302 (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2014_2.aspx).
