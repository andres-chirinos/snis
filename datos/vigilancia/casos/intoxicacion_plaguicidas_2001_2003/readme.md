---
type: Dataset
title: "Intoxicación por organofosforados y carbamatos (2001-2003)"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2001-2003. Fuente: SNIS, formularios 302."
resource: "/datos/vigilancia/casos/intoxicacion_plaguicidas_2001_2003/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "intoxicación"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/intoxicacion_plaguicidas_2001_2003/datapackage.json"
    title: "Data Package de Intoxicación por organofosforados y carbamatos (2001-2003)"
  - id: "snis-form-302"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2001.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Intoxicación por organofosforados y carbamatos (2001-2003)"
  coverage:
    temporal:
      start: "2001-01-01"
      end: "2003-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/intoxicacion_plaguicidas_2001_2003/datapackage.json
      sha256: cd6547278a84159e8a5651aef5304b71c8b237d0ded55ebe2ce2c8b6ffd2cec2
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/intoxicacion_plaguicidas_2001_2003/datapackage.json
      sha256: cd6547278a84159e8a5651aef5304b71c8b237d0ded55ebe2ce2c8b6ffd2cec2
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/intoxicacion_plaguicidas_2001_2003/datos.parquet
      sha256: 918a89914c8aeb69723366bd9615c45d6f0d92b7bfdeb9c04722b597a6757ac1
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 12101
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
      path: /datos/vigilancia/casos/intoxicacion_plaguicidas_2004_2020/readme.md
    - predicate: skos:related
      path: /datos/vigilancia/casos/intoxicacion_plaguicidas_2021_2025/readme.md
---
# Intoxicación por organofosforados y carbamatos (2001-2003)

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2001-2003. Fuente: SNIS, formularios 302.[^datapackage][^snis-form-302]

## Qué es

| | |
| --- | --- |
| Gestiones | 2001-2003 |
| Periodicidad | semanal |
| Municipios con registros | 215 |
| Desagregación | agente |
| Filas | 2.466 |

Valores de `agente` (agente):

- organofosforados y carbamatos (2001-2003)

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2001 | 2.208 |
| 2002 | 1.903 |
| 2003 | 1.700 |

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
| `agente` | string | Agente de la intoxicación. |
| `casos` | integer | Número de casos en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(casos) as casos
from 'datos/vigilancia/casos/intoxicacion_plaguicidas_2001_2003/datos.parquet'
group by gestion order by gestion;

-- Por gestión y agente
select gestion, agente, sum(casos) as casos
from 'datos/vigilancia/casos/intoxicacion_plaguicidas_2001_2003/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/intoxicacion_plaguicidas_2001_2003/datos.parquet'
where gestion = 2003 group by all order by casos desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- Intoxicación por organofosforados y carbamatos (2001-2003) (este dataset): 2001-2003, formulario 302.
- [Intoxicación por plaguicidas (2004-2020)](../../../vigilancia/casos/intoxicacion_plaguicidas_2004_2020/readme.md): 2004-2020, formulario 302, 302a.
- [Intoxicación por plaguicidas (2021-2025)](../../../vigilancia/casos/intoxicacion_plaguicidas_2021_2025/readme.md): 2021-2025, formulario 302a.

Las categorías de `agente` cambian entre estos periodos; el readme de cada uno las lista. Consultarlos juntos como una serie supone que los conjuntos de categorías de cada periodo cuentan, en total, lo mismo.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(casos) as casos
from read_parquet([
    'datos/vigilancia/casos/intoxicacion_plaguicidas_2001_2003/datos.parquet',
    'datos/vigilancia/casos/intoxicacion_plaguicidas_2004_2020/datos.parquet',
    'datos/vigilancia/casos/intoxicacion_plaguicidas_2021_2025/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2001-2003 | 302 | 90.- Organosfosforados |  |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- 302, grupo 13 (intoxicaciones), 2001-2003: la variable tiene una sola columna, "TOTAL-M". Se publica sin sexo, como total. Evidencia: la magnitud es la de un total de ambos sexos. Organofosforados suma de 1.700 a 2.208 por gestión en 2001-2003, y plaguicidas, sin sexo, suma 2.170 en 2004 y 2.077 en 2005.

[^datapackage]: Data Package de Intoxicación por organofosforados y carbamatos (2001-2003) (`datapackage.json`).
[^snis-form-302]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302 (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2001.aspx).
