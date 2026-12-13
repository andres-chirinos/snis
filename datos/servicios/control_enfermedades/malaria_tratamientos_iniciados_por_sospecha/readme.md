---
type: Dataset
title: "Malaria: tratamientos iniciados por sospecha"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2007-2014. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/control_enfermedades/malaria_tratamientos_iniciados_por_sospecha/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/malaria_tratamientos_iniciados_por_sospecha/datapackage.json"
    title: "Data Package de Malaria: tratamientos iniciados por sospecha"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Malaria: tratamientos iniciados por sospecha"
  coverage:
    temporal:
      start: "2007-01-01"
      end: "2014-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/malaria_tratamientos_iniciados_por_sospecha/datapackage.json
      sha256: abf22f35e733982da451dcbba69bfe313a28c23d44982cde89677299ece068ce
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/malaria_tratamientos_iniciados_por_sospecha/datapackage.json
      sha256: abf22f35e733982da451dcbba69bfe313a28c23d44982cde89677299ece068ce
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/malaria_tratamientos_iniciados_por_sospecha/datos.parquet
      sha256: f7f6b37699a683fbd6aa8214bca64bc7988de2fb2dd7169f4049328b16f771e7
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 10349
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
      path: /datos/servicios/control_enfermedades/malaria_tratamientos_iniciados_en_el_mes/readme.md
    - predicate: skos:related
      path: /datos/servicios/control_enfermedades/malaria_tratamientos_iniciados_en_el_mes_para_p_falciparu/readme.md
    - predicate: skos:related
      path: /datos/servicios/control_enfermedades/malaria_tratamientos_iniciados_en_el_mes_para_p_vivax/readme.md
    - predicate: skos:related
      path: /datos/servicios/control_enfermedades/malaria_tratamientos_iniciados_en_el_mes_por_agente_comun/readme.md
    - predicate: skos:related
      path: /datos/servicios/control_enfermedades/malaria_tratamientos_iniciados_en_el_mes_por_personal_de/readme.md
---
# Malaria: tratamientos iniciados por sospecha

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2007-2014. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2007-2014 |
| Periodicidad | mensual |
| Municipios con registros | 138 |
| Desagregación | sexo, especie |
| Filas | 2.101 |

Valores de `especie` (especie):

- P. falciparum (2010-2013)
- P. vivax (2010-2013)

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2007 | 3.553 |
| 2008 | 3.850 |
| 2009 | 2.420 |
| 2010 | 1.488 |
| 2011 | 424 |
| 2012 | 482 |
| 2013 | 377 |
| 2014 | 130 |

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
from 'datos/servicios/control_enfermedades/malaria_tratamientos_iniciados_por_sospecha/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/malaria_tratamientos_iniciados_por_sospecha/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/malaria_tratamientos_iniciados_por_sospecha/datos.parquet'
where gestion = 2014 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Malaria: tratamientos iniciados en el mes](../../../servicios/control_enfermedades/malaria_tratamientos_iniciados_en_el_mes/readme.md): 2001-2003, formulario 301.
- [Malaria: tratamientos iniciados en el mes para p.falciparu](../../../servicios/control_enfermedades/malaria_tratamientos_iniciados_en_el_mes_para_p_falciparu/readme.md): 2004, formulario 301.
- [Malaria: tratamientos iniciados en el mes para p.vivax](../../../servicios/control_enfermedades/malaria_tratamientos_iniciados_en_el_mes_para_p_vivax/readme.md): 2004, formulario 301.
- [Malaria: tratamientos iniciados en el mes por agente comun](../../../servicios/control_enfermedades/malaria_tratamientos_iniciados_en_el_mes_por_agente_comun/readme.md): 2005-2006, formulario 301.
- [Malaria: tratamientos iniciados en el mes por personal de](../../../servicios/control_enfermedades/malaria_tratamientos_iniciados_en_el_mes_por_personal_de/readme.md): 2005-2006, formulario 301.
- Malaria: tratamientos iniciados por sospecha (este dataset): 2007-2014, formulario 301.

Los tratamientos de malaria iniciados cambian de categorías casi cada gestión: en total (2001-2003), por especie (2004), por quién trata (2005-2006) y por sospecha (2007-2014). En 2001-2003 el formulario cuenta también los tratamientos iniciados por sospecha, en otro dataset. Consultarlos juntos como una serie supone que las categorías de cada gestión suman todos los tratamientos iniciados.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/control_enfermedades/malaria_tratamientos_iniciados_en_el_mes/datos.parquet',
    'datos/servicios/control_enfermedades/malaria_tratamientos_iniciados_en_el_mes_para_p_falciparu/datos.parquet',
    'datos/servicios/control_enfermedades/malaria_tratamientos_iniciados_en_el_mes_para_p_vivax/datos.parquet',
    'datos/servicios/control_enfermedades/malaria_tratamientos_iniciados_en_el_mes_por_agente_comun/datos.parquet',
    'datos/servicios/control_enfermedades/malaria_tratamientos_iniciados_en_el_mes_por_personal_de/datos.parquet',
    'datos/servicios/control_enfermedades/malaria_tratamientos_iniciados_por_sospecha/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2007-2009 | 301 | Tratamientos iniciados por sospecha |  |
| 2010-2011 | 301 | Tratamientos iniciados por sospecha | 1.0.4 (2013) |
| 2012 | 301 | l 21.4 Tratamientos iniciados por sospecha | 1.0.4 (2013) |
| 2013 | 301 | Tratamientos iniciados por sospecha | 1.0.4 (2013) |
| 2014 | 301 | 21.4 Tratamientos iniciados por sospecha | 2.0.0 (2014) |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- Algunas variables no tienen columnas de detalle con valores, sólo el total: se publica el total, sin desagregación.

[^datapackage]: Data Package de Malaria: tratamientos iniciados por sospecha (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
