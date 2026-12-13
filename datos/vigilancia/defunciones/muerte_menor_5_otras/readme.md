---
type: Dataset
title: "Muerte en menores de 5 años por otras causas"
description: "Muertes por esta causa en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2001-2025. Fuente: SNIS, formularios 302, 302a."
resource: "/datos/vigilancia/defunciones/muerte_menor_5_otras/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "defunciones"
  - "perinatal e infantil"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/defunciones/muerte_menor_5_otras/datapackage.json"
    title: "Data Package de Muerte en menores de 5 años por otras causas"
  - id: "snis-form-302"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302"
  - id: "snis-form-302a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Muerte en menores de 5 años por otras causas"
  coverage:
    temporal:
      start: "2001-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/defunciones/muerte_menor_5_otras/datapackage.json
      sha256: 5641c13cb3875991e59e663fbfcc5c9048f8b1badf2d06cdad12a0e957cd74f9
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/defunciones/muerte_menor_5_otras/datapackage.json
      sha256: 5641c13cb3875991e59e663fbfcc5c9048f8b1badf2d06cdad12a0e957cd74f9
      format: parquet
  distributions:
    - path: /datos/vigilancia/defunciones/muerte_menor_5_otras/datos.parquet
      sha256: 6874f742071772d6bd103c17b5f8fcf879c6effa8c1952dca4f99832c485b6ec
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 75835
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
# Muerte en menores de 5 años por otras causas

Muertes por esta causa en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2001-2025. Fuente: SNIS, formularios 302, 302a.[^datapackage][^snis-form-302][^snis-form-302a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2001-2025 |
| Periodicidad | semanal |
| Municipios con registros | 327 |
| Desagregación | sexo, edad, lugar |
| Filas | 21.013 |

Valores de `lugar` (lugar):

- dentro (2001-2003, 2005-2025)
- fuera (2005-2025)

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2015-2025 | <6m, 6-11m, 1-4 |

Total por gestión:

| Gestión | Defunciones |
| ---: | ---: |
| 2001 | 672 |
| 2002 | 748 |
| 2003 | 805 |
| 2004 | 1.487 |
| 2005 | 1.520 |
| 2006 | 1.334 |
| 2007 | 1.301 |
| 2008 | 1.359 |
| 2009 | 1.595 |
| 2010 | 1.655 |
| 2011 | 1.636 |
| 2012 | 1.805 |
| 2013 | 1.844 |
| 2014 | 1.619 |
| 2015 | 1.017 |
| 2016 | 1.131 |
| 2017 | 1.199 |
| 2018 | 1.172 |
| 2019 | 986 |
| 2020 | 969 |
| 2021 | 861 |
| 2022 | 912 |
| 2023 | 871 |
| 2024 | 1.012 |
| 2025 | 1.080 |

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
| `edad_desde` | number | Edad mínima de la banda, en años (6 meses = 0,5). |
| `edad_hasta` | number | Edad máxima de la banda, en años, sin incluir. Vacía si la banda no tiene límite. |
| `edad_grupo` | string | Banda de edad en texto corto: "<6m" (menos de 6 meses), "1-4", "60+". |
| `lugar` | string | Dónde ocurrió la atención o el evento: dentro o fuera del establecimiento; servicio o domicilio. |
| `defunciones` | integer | Número de defunciones en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(defunciones) as defunciones
from 'datos/vigilancia/defunciones/muerte_menor_5_otras/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(defunciones) as defunciones
from 'datos/vigilancia/defunciones/muerte_menor_5_otras/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(defunciones) as defunciones
from 'datos/vigilancia/defunciones/muerte_menor_5_otras/datos.parquet'
where gestion = 2025 group by all order by defunciones desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2001-2003 | 302 | 74.- Muerte menor de 5 años por otras causas | 1.0.4 (2013) |
| 2004 | 302 | 42 Muerte menor de 5 años por otras causas |  |
| 2005-2007 | 302 | 43 Muerte menor de 5 años por otras causas | 1.0.4 (2013) |
| 2008-2009 | 302 | 42 Muerte menor de 5 años por otras causas | 1.0.4 (2013) |
| 2010-2013 | 302 | Muerte menor de 5 años por otras causas | 1.0.4 (2013) |
| 2014 | 302 | Muerte menor de 5 años por otras causas | 2.0.0 (2014) |
| 2015 | 302a | Muerte menor de 5 años por otras causas | 3.0.1 (2016) |
| 2016 | 302a | Muerte menor de 5 años por otras causas | 3.0.2 (2016) |
| 2017 | 302a | Muerte menor de 5 años por otras causas | 4.0.0 (2018) |
| 2018 | 302a | Muerte menor de 5 años por otras causas | 4.0.1 (2018) |
| 2019-2020 | 302a | Muerte menor de 5 años por otras causas | 5.0.1 (2020) |
| 2021 | 302a | Muerte menor de 5 años por otras causas | 6.0.0 (2021) |
| 2022-2023 | 302a | Muerte menor de 5 años por otras causas | 6.0.1 (2022) |
| 2024-2025 | 302a | 4. Muerte menor de 5 años por otras causas | 7.0.1 (2026) |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- 302, 2001-2007: en las variables cuyas columnas "-M" siempre valen 0, "TOTAL-H" es igual a "TOTAL": "-H" contiene a ambos sexos. Esas variables no tienen sexo. En 2004 el grupo 09 (mortalidad) tampoco tiene sexo: hay 79 muertes maternas en "-H" y 94 en "-M".
- Algunas variables no tienen columnas de detalle con valores, sólo el total: se publica el total, sin desagregación.

[^datapackage]: Data Package de Muerte en menores de 5 años por otras causas (`datapackage.json`).
[^snis-form-302]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302 (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2014_2.aspx).
[^snis-form-302a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx).
