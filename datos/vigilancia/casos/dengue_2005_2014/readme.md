---
type: Dataset
title: "Dengue por clasificación clínica (2005-2014)"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2005-2014. Fuente: SNIS, formularios 302."
resource: "/datos/vigilancia/casos/dengue_2005_2014/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "vectorial"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/dengue_2005_2014/datapackage.json"
    title: "Data Package de Dengue por clasificación clínica (2005-2014)"
  - id: "snis-form-302"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Dengue por clasificación clínica (2005-2014)"
  coverage:
    temporal:
      start: "2005-01-01"
      end: "2014-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/dengue_2005_2014/datapackage.json
      sha256: a81898e9ba191b0b27b129431b98dacd7bfa59b9d48cea402d2ccbcb1be4c565
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/dengue_2005_2014/datapackage.json
      sha256: a81898e9ba191b0b27b129431b98dacd7bfa59b9d48cea402d2ccbcb1be4c565
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/dengue_2005_2014/datos.parquet
      sha256: ce04d22259cb425725a3cec286b9b3fb71f4e95e1c1d35cae90e5b5a25c59e27
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 93768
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
      path: /datos/vigilancia/casos/dengue_2002_2004/readme.md
    - predicate: skos:related
      path: /datos/vigilancia/casos/dengue_2015_2018/readme.md
    - predicate: skos:related
      path: /datos/vigilancia/casos/dengue_2019_2025/readme.md
    - predicate: skos:related
      path: /datos/vigilancia/casos/dengue_seccion_metaxenicas/readme.md
---
# Dengue por clasificación clínica (2005-2014)

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2005-2014. Fuente: SNIS, formularios 302.[^datapackage][^snis-form-302]

## Qué es

| | |
| --- | --- |
| Gestiones | 2005-2014 |
| Periodicidad | semanal |
| Municipios con registros | 166 |
| Desagregación | clasificación, edad |
| Filas | 29.984 |

Valores de `clasificacion` (clasificación):

- clásico (2005-2014)
- hemorrágico (2005-2014)

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2005-2007 | <1, 1-4, 5-14, 15-59, 60+ |
| 2008-2014 | <1, 1-4, 5-9, 10-20, 21-59, 60+ |

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2005 | 5.223 |
| 2006 | 2.575 |
| 2007 | 7.432 |
| 2008 | 8.089 |
| 2009 | 84.418 |
| 2010 | 9.675 |
| 2011 | 41.327 |
| 2012 | 42.483 |
| 2013 | 18.466 |
| 2014 | 22.625 |

## Cómo utilizar

Cada fila da el número de casos de un periodo, un municipio y una población. Para obtener un total, sume las filas: el dataset no tiene filas de total. Una combinación sin fila significa que no hubo registros. Las convenciones de tiempo, territorio y población están en el [catálogo](../../../README.md#cómo-leer-los-datos).

| Columna | Tipo | Descripción |
| --- | --- | --- |
| `gestion` | integer | Año calendario (gestión) del registro. |
| `semana` | integer | Semana epidemiológica, de 1 a 53. Va de domingo a sábado. |
| `fecha_inicio` | date | Primer día de la semana o del mes. |
| `departamento` | string | Nombre del departamento. |
| `municipio` | string | Nombre del municipio. |
| `municipio_codigo` | string | Código del municipio, 6 dígitos: departamento (2), provincia (2) y municipio (2). |
| `clasificacion` | string | Clasificación. |
| `edad_desde` | number | Edad mínima de la banda, en años (6 meses = 0,5). |
| `edad_hasta` | number | Edad máxima de la banda, en años, sin incluir. Vacía si la banda no tiene límite. |
| `edad_grupo` | string | Banda de edad en texto corto: "<6m" (menos de 6 meses), "1-4", "60+". |
| `casos` | integer | Número de casos en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(casos) as casos
from 'datos/vigilancia/casos/dengue_2005_2014/datos.parquet'
group by gestion order by gestion;

-- Por gestión y clasificacion
select gestion, clasificacion, sum(casos) as casos
from 'datos/vigilancia/casos/dengue_2005_2014/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/dengue_2005_2014/datos.parquet'
where gestion = 2014 group by all order by casos desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Dengue hemorrágico (2002-2004)](../../../vigilancia/casos/dengue_2002_2004/readme.md): 2002-2004, formulario 302.
- Dengue por clasificación clínica (2005-2014) (este dataset): 2005-2014, formulario 302.
- [Dengue grave (2015-2018)](../../../vigilancia/casos/dengue_2015_2018/readme.md): 2015-2018, formulario 302a.
- [Dengue por clasificación clínica (2019-2025)](../../../vigilancia/casos/dengue_2019_2025/readme.md): 2019-2025, formulario 302a.

Las categorías de `clasificacion` cambian entre estos periodos; el readme de cada uno las lista. Consultarlos juntos como una serie supone que los conjuntos de categorías de cada periodo cuentan, en total, lo mismo.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(casos) as casos
from read_parquet([
    'datos/vigilancia/casos/dengue_2002_2004/datos.parquet',
    'datos/vigilancia/casos/dengue_2005_2014/datos.parquet',
    'datos/vigilancia/casos/dengue_2015_2018/datos.parquet',
    'datos/vigilancia/casos/dengue_2019_2025/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

- [Dengue (sección enfermedades metaxénicas)](../../../vigilancia/casos/dengue_seccion_metaxenicas/readme.md): 2001-2020, formulario 302, 302a.
- [Dengue hemorrágico (2002-2004)](../../../vigilancia/casos/dengue_2002_2004/readme.md): 2002-2004, formulario 302.
- Dengue por clasificación clínica (2005-2014) (este dataset): 2005-2014, formulario 302.
- [Dengue grave (2015-2018)](../../../vigilancia/casos/dengue_2015_2018/readme.md): 2015-2018, formulario 302a.
- [Dengue por clasificación clínica (2019-2025)](../../../vigilancia/casos/dengue_2019_2025/readme.md): 2019-2025, formulario 302a.

El formulario registra el dengue en dos secciones, con cifras distintas: enfermedades metaxénicas (2001-2004 y 2015-2020), sin clasificación clínica, y dengue por clasificación clínica. En 2015-2018 la clasificación clínica sólo tiene dengue grave: la mayoría de los casos de esos años está en la sección de enfermedades metaxénicas. No las sume: un caso puede estar en ambas.

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador. Los códigos CIE-10 son las categorías de 3 caracteres de los diagnósticos que esas reglas cuentan; los códigos completos están en `datapackage.json` (`snis.procedencia`).

| Gestiones | Formulario | Variable del tablero | SOAPS | CIE-10 |
| --- | --- | --- | --- | --- |
| 2005-2006 | 302 | 6 Dengue hemorrágico; 7 Dengue clasico | 1.0.4 (2013) | A90 A91 |
| 2007 | 302 | 6 Dengue hemorrágico; 7 Dengue Clásico | 1.0.4 (2013) | A90 A91 |
| 2008-2009 | 302 | 6 Dengue hemorrágico; 7 Dengue clasico | 1.0.4 (2013) | A90 A91 |
| 2010-2013 | 302 | Dengue clasico; Dengue hemorrágico | 1.0.4 (2013) | A90 A91 |
| 2014 | 302 | Dengue clasico; Dengue hemorrágico | 2.0.0 (2014) | A90 A91 |

[^datapackage]: Data Package de Dengue por clasificación clínica (2005-2014) (`datapackage.json`).
[^snis-form-302]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302 (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2014_2.aspx).
