---
type: Dataset
title: "Malaria (2001-2009)"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2001-2009. Fuente: SNIS, formularios 302."
resource: "/datos/vigilancia/casos/malaria_2001_2009/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "vectorial"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/malaria_2001_2009/datapackage.json"
    title: "Data Package de Malaria (2001-2009)"
  - id: "snis-form-302"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2009.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Malaria (2001-2009)"
  coverage:
    temporal:
      start: "2001-01-01"
      end: "2009-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/malaria_2001_2009/datapackage.json
      sha256: 82e2aed50abe6708d1eb800d959db8a858115d1e7b7b0c5d412f73ee2b84cb0e
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/malaria_2001_2009/datapackage.json
      sha256: 82e2aed50abe6708d1eb800d959db8a858115d1e7b7b0c5d412f73ee2b84cb0e
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/malaria_2001_2009/datos.parquet
      sha256: cc8e8752f40b9428b7d182b2edf924756651b7f3abb5dbd8656e1a86d2dddf77
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 179624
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
      path: /datos/vigilancia/casos/malaria_2010_2014/readme.md
    - predicate: skos:related
      path: /datos/vigilancia/casos/malaria_2015_2025/readme.md
    - predicate: skos:related
      path: /datos/vigilancia/casos/malaria_sospecha/readme.md
---
# Malaria (2001-2009)

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2001-2009. Fuente: SNIS, formularios 302.[^datapackage][^snis-form-302]

## Qué es

| | |
| --- | --- |
| Gestiones | 2001-2009 |
| Periodicidad | semanal |
| Municipios con registros | 259 |
| Desagregación | sexo, edad |
| Filas | 54.510 |

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2001-2007 | <1, 1-4, 5-14, 15-59, 60+ |
| 2008-2009 | <1, 1-4, 5-9, 10-20, 21-59, 60+ |

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2001 | 24.739 |
| 2002 | 25.296 |
| 2003 | 50.402 |
| 2004 | 49.912 |
| 2005 | 104.300 |
| 2006 | 108.147 |
| 2007 | 91.536 |
| 2008 | 63.755 |
| 2009 | 44.620 |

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
| `sexo` | string | mujer u hombre. |
| `edad_desde` | number | Edad mínima de la banda, en años (6 meses = 0,5). |
| `edad_hasta` | number | Edad máxima de la banda, en años, sin incluir. Vacía si la banda no tiene límite. |
| `edad_grupo` | string | Banda de edad en texto corto: "<6m" (menos de 6 meses), "1-4", "60+". |
| `casos` | integer | Número de casos en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(casos) as casos
from 'datos/vigilancia/casos/malaria_2001_2009/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(casos) as casos
from 'datos/vigilancia/casos/malaria_2001_2009/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/malaria_2001_2009/datos.parquet'
where gestion = 2009 group by all order by casos desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- Malaria (2001-2009) (este dataset): 2001-2009, formulario 302.
- [Malaria (2010-2014)](../../../vigilancia/casos/malaria_2010_2014/readme.md): 2010-2014, formulario 302.
- [Malaria (2015-2025)](../../../vigilancia/casos/malaria_2015_2025/readme.md): 2015-2025, formulario 302a.

En 2010-2014 la variable es "Malaria confirmados" y el formulario notifica los casos sospechosos aparte; antes y después, "Malaria". Consultarlos juntos como una serie supone que las definiciones cuentan lo mismo.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(casos) as casos
from read_parquet([
    'datos/vigilancia/casos/malaria_2001_2009/datos.parquet',
    'datos/vigilancia/casos/malaria_2010_2014/datos.parquet',
    'datos/vigilancia/casos/malaria_2015_2025/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

- Malaria (2001-2009) (este dataset): 2001-2009, formulario 302.
- [Malaria (2010-2014)](../../../vigilancia/casos/malaria_2010_2014/readme.md): 2010-2014, formulario 302.
- [Malaria (sospecha)](../../../vigilancia/casos/malaria_sospecha/readme.md): 2010-2014, formulario 302.
- [Malaria (2015-2025)](../../../vigilancia/casos/malaria_2015_2025/readme.md): 2015-2025, formulario 302a.

En 2010-2014 el formulario notifica por separado los casos de malaria confirmados y los sospechosos; antes y después, una sola variable, "Malaria". Consultarlos juntos como una serie supone que "Malaria" equivale a los confirmados, o a confirmados más sospechosos; el formulario no dice cuál.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(casos) as casos
from read_parquet([
    'datos/vigilancia/casos/malaria_2001_2009/datos.parquet',
    'datos/vigilancia/casos/malaria_2010_2014/datos.parquet',
    'datos/vigilancia/casos/malaria_sospecha/datos.parquet',
    'datos/vigilancia/casos/malaria_2015_2025/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2001-2003 | 302 | 91.- Malaria |  |
| 2004 | 302 | 23 Malaria |  |
| 2005-2006 | 302 | 26 Malaria |  |
| 2007 | 302 | 25 Malaria |  |
| 2008-2009 | 302 | 26 Malaria |  |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- 302, 2001-2007: en las variables cuyas columnas "-M" siempre valen 0, "TOTAL-H" es igual a "TOTAL": "-H" contiene a ambos sexos. Esas variables no tienen sexo. En 2004 el grupo 09 (mortalidad) tampoco tiene sexo: hay 79 muertes maternas en "-H" y 94 en "-M".

[^datapackage]: Data Package de Malaria (2001-2009) (`datapackage.json`).
[^snis-form-302]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302 (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2009.aspx).
