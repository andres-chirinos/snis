---
type: Dataset
title: "Tuberculosis: resultado del tratamiento"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2005-2007. Fuente: SNIS, formularios 302."
resource: "/datos/vigilancia/casos/tuberculosis_resultado_tratamiento/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "tuberculosis y lepra"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/tuberculosis_resultado_tratamiento/datapackage.json"
    title: "Data Package de Tuberculosis: resultado del tratamiento"
  - id: "snis-form-302"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2007.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Tuberculosis: resultado del tratamiento"
  coverage:
    temporal:
      start: "2005-01-01"
      end: "2007-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/tuberculosis_resultado_tratamiento/datapackage.json
      sha256: f2860fd34760bd6af4e831407cfc703fe24eb1cf5caf3ef20de6ca1a86a85628
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/tuberculosis_resultado_tratamiento/datapackage.json
      sha256: f2860fd34760bd6af4e831407cfc703fe24eb1cf5caf3ef20de6ca1a86a85628
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/tuberculosis_resultado_tratamiento/datos.parquet
      sha256: 7b046da508f3fdf050e67f3b618e6f6d538aab86e1b5fd1965c02ca194edc598
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 16070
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
---
# Tuberculosis: resultado del tratamiento

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2005-2007. Fuente: SNIS, formularios 302.[^datapackage][^snis-form-302]

## Qué es

| | |
| --- | --- |
| Gestiones | 2005-2007 |
| Periodicidad | semanal |
| Municipios con registros | 203 |
| Desagregación | resultado, sexo, edad |
| Filas | 3.158 |

Valores de `resultado` (resultado):

- curado (2005-2007)
- fracaso terapéutico (2005-2007)

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2005-2007 | <1, 1-4, 5-14, 15-59, 60+ |

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2005 | 1.501 |
| 2006 | 2.010 |
| 2007 | 2.124 |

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
| `resultado` | string | Resultado. |
| `sexo` | string | mujer u hombre. |
| `edad_desde` | number | Edad mínima de la banda, en años (6 meses = 0,5). |
| `edad_hasta` | number | Edad máxima de la banda, en años, sin incluir. Vacía si la banda no tiene límite. |
| `edad_grupo` | string | Banda de edad en texto corto: "<6m" (menos de 6 meses), "1-4", "60+". |
| `casos` | integer | Número de casos en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(casos) as casos
from 'datos/vigilancia/casos/tuberculosis_resultado_tratamiento/datos.parquet'
group by gestion order by gestion;

-- Por gestión y resultado
select gestion, resultado, sum(casos) as casos
from 'datos/vigilancia/casos/tuberculosis_resultado_tratamiento/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/tuberculosis_resultado_tratamiento/datos.parquet'
where gestion = 2007 group by all order by casos desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2005-2006 | 302 | 33 Enfermos curados; 34 Fracaso terapeutico |  |
| 2007 | 302 | 32 Enfermos curados; 33 Fracaso terapeutico |  |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- 302, 2001-2007: en las variables cuyas columnas "-M" siempre valen 0, "TOTAL-H" es igual a "TOTAL": "-H" contiene a ambos sexos. Esas variables no tienen sexo. En 2004 el grupo 09 (mortalidad) tampoco tiene sexo: hay 79 muertes maternas en "-H" y 94 en "-M".

[^datapackage]: Data Package de Tuberculosis: resultado del tratamiento (`datapackage.json`).
[^snis-form-302]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302 (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2007.aspx).
