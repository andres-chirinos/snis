---
type: Dataset
title: "Nacidos vivos atendidos por partera capacitada"
description: "Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2008-2014. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/salud_materna_neonatal/nacidos_vivos_atendidos_por_partera_capacitada/datos.parquet"
status: stable
tags:
  - "servicios"
  - "salud_materna_neonatal"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/salud_materna_neonatal/nacidos_vivos_atendidos_por_partera_capacitada/datapackage.json"
    title: "Data Package de Nacidos vivos atendidos por partera capacitada"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Nacidos vivos atendidos por partera capacitada"
  coverage:
    temporal:
      start: "2008-01-01"
      end: "2014-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/salud_materna_neonatal/nacidos_vivos_atendidos_por_partera_capacitada/datapackage.json
      sha256: a70da7c07650fc8990520cb698770892bdc1804d7abc8b5609411e5e37419e5c
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/salud_materna_neonatal/nacidos_vivos_atendidos_por_partera_capacitada/datapackage.json
      sha256: a70da7c07650fc8990520cb698770892bdc1804d7abc8b5609411e5e37419e5c
      format: parquet
  distributions:
    - path: /datos/servicios/salud_materna_neonatal/nacidos_vivos_atendidos_por_partera_capacitada/datos.parquet
      sha256: ad78c60b2e36e69b5ff687a75321e7d6eb3a8e14293d8fbb9bf70e161c3c73e0
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 24544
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
      path: /datos/servicios/salud_materna_neonatal/nacidos_vivos_atendidos_por_partera_capacitada_u/readme.md
    - predicate: skos:related
      path: /datos/servicios/salud_materna_neonatal/nacidos_vivos_atendidos_por_partera/readme.md
---
# Nacidos vivos atendidos por partera capacitada

Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2008-2014. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2008-2014 |
| Periodicidad | mensual |
| Municipios con registros | 307 |
| Desagregación | lugar |
| Filas | 6.988 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2008 | 3.685 |
| 2009 | 3.055 |
| 2010 | 2.973 |
| 2011 | 2.906 |
| 2012 | 2.303 |
| 2013 | 2.352 |
| 2014 | 1.780 |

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
from 'datos/servicios/salud_materna_neonatal/nacidos_vivos_atendidos_por_partera_capacitada/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/salud_materna_neonatal/nacidos_vivos_atendidos_por_partera_capacitada/datos.parquet'
where gestion = 2014 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Nacidos vivos atendidos por partera capacitada u](../../../servicios/salud_materna_neonatal/nacidos_vivos_atendidos_por_partera_capacitada_u/readme.md): 2001-2007, formulario 301.
- Nacidos vivos atendidos por partera capacitada (este dataset): 2008-2014, formulario 301.
- [Nacidos vivos atendidos por partera](../../../servicios/salud_materna_neonatal/nacidos_vivos_atendidos_por_partera/readme.md): 2015-2025, formulario 301a.

La variable cambia de nombre: "por partera capacitada u…" (2001-2007, el tablero corta el nombre), "por partera capacitada" (2008-2014) y "por partera" (desde 2015). Consultarlos juntos como una serie supone que las tres cuentan lo mismo.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/salud_materna_neonatal/nacidos_vivos_atendidos_por_partera_capacitada_u/datos.parquet',
    'datos/servicios/salud_materna_neonatal/nacidos_vivos_atendidos_por_partera_capacitada/datos.parquet',
    'datos/servicios/salud_materna_neonatal/nacidos_vivos_atendidos_por_partera/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2008 | 301 | Nacidos vivos atendidos por partera capacitada |  |
| 2009-2011 | 301 | Nacidos vivos atendidos por partera capacitada | 1.0.4 (2013) |
| 2012 | 301 | l 12.7 Nacidos vivos atendidos por partera capacitada | 1.0.4 (2013) |
| 2013 | 301 | Nacidos vivos atendidos por partera capacitada | 1.0.4 (2013) |
| 2014 | 301 | 12.7 Nacidos vivos atendidos por partera capacitada | 2.0.0 (2014) |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- Algunas variables no tienen columnas de detalle con valores, sólo el total: se publica el total, sin desagregación.

[^datapackage]: Data Package de Nacidos vivos atendidos por partera capacitada (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
