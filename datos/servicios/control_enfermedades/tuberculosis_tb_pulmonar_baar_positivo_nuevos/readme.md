---
type: Dataset
title: "Tuberculosis: TBP BAAR (+) nuevos"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2008-2023. Fuente: SNIS, formularios 301, 301a."
resource: "/datos/servicios/control_enfermedades/tuberculosis_tb_pulmonar_baar_positivo_nuevos/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/tuberculosis_tb_pulmonar_baar_positivo_nuevos/datapackage.json"
    title: "Data Package de Tuberculosis: TBP BAAR (+) nuevos"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2023.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Tuberculosis: TBP BAAR (+) nuevos"
  coverage:
    temporal:
      start: "2008-01-01"
      end: "2023-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/tuberculosis_tb_pulmonar_baar_positivo_nuevos/datapackage.json
      sha256: 3366cf8cf8f512cf6287b8964f21aa5dabe0455d611debe59a26f229a8ffa8e0
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/tuberculosis_tb_pulmonar_baar_positivo_nuevos/datapackage.json
      sha256: 3366cf8cf8f512cf6287b8964f21aa5dabe0455d611debe59a26f229a8ffa8e0
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/tuberculosis_tb_pulmonar_baar_positivo_nuevos/datos.parquet
      sha256: 7a00bfffa3f85e1a01b7994568e1d94f2bdc74733b0998a7469513c5b2a516ce
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 68868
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
      path: /datos/servicios/control_enfermedades/tuberculosis_tb_pulmonar_bacteriologicamente_confirmados_nue/readme.md
---
# Tuberculosis: TBP BAAR (+) nuevos

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2008-2023. Fuente: SNIS, formularios 301, 301a.[^datapackage][^snis-form-301][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2008-2023 |
| Periodicidad | mensual |
| Municipios con registros | 327 |
| Desagregación | sexo |
| Filas | 24.803 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2008 | 5.362 |
| 2009 | 5.870 |
| 2010 | 5.608 |
| 2011 | 6.087 |
| 2012 | 5.876 |
| 2013 | 5.875 |
| 2014 | 5.657 |
| 2015 | 5.416 |
| 2016 | 5.453 |
| 2017 | 5.185 |
| 2018 | 5.759 |
| 2019 | 5.648 |
| 2020 | 4.446 |
| 2021 | 5.609 |
| 2022 | 6.325 |
| 2023 | 7.517 |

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
from 'datos/servicios/control_enfermedades/tuberculosis_tb_pulmonar_baar_positivo_nuevos/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/tuberculosis_tb_pulmonar_baar_positivo_nuevos/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/tuberculosis_tb_pulmonar_baar_positivo_nuevos/datos.parquet'
where gestion = 2023 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- Tuberculosis: TBP BAAR (+) nuevos (este dataset): 2008-2023, formulario 301, 301a.
- [Tuberculosis: TB pulmonar bacteriologicamente confirmados (nuevos y recaidas)](../../../servicios/control_enfermedades/tuberculosis_tb_pulmonar_bacteriologicamente_confirmados_nue/readme.md): 2024-2025, formulario 301a.

Hasta 2023 el formulario cuenta los casos nuevos de tuberculosis pulmonar con baciloscopía (BAAR) positiva; desde 2024, los casos nuevos y recaídas confirmados por cualquier prueba bacteriológica. La definición nueva es más amplia. Consultarlos juntos como una serie supone que las dos definiciones cuentan lo mismo.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/control_enfermedades/tuberculosis_tb_pulmonar_baar_positivo_nuevos/datos.parquet',
    'datos/servicios/control_enfermedades/tuberculosis_tb_pulmonar_bacteriologicamente_confirmados_nue/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2008-2011 | 301 | N° de TBP BAAR (+) nuevos | 1.0.4 (2013) |
| 2012 | 301 | l 23.2 N° de TBP BAAR (+) nuevos | 1.0.4 (2013) |
| 2013 | 301 | N° de TBP BAAR (+) nuevos | 1.0.4 (2013) |
| 2014 | 301 | 23.2 N° de TBP BAAR (+) nuevos | 2.0.0 (2014) |
| 2015 | 301a | Total N° de TBP BAAR (+) nuevos | 3.0.1 (2016) |
| 2016 | 301a | N° de TBP BAAR (+) nuevos | 3.0.2 (2016) |
| 2017 | 301a | N° de TBP BAAR (+) nuevos | 4.0.0 (2018) |
| 2018 | 301a | N° de TBP BAAR (+) nuevos | 4.0.1 (2018) |
| 2019-2020 | 301a | N° de TBP BAAR (+) nuevos | 5.0.1 (2020) |
| 2021 | 301a | N° de TBP BAAR (+) nuevos | 6.0.0 (2021) |
| 2022-2023 | 301a | N° de TBP BAAR (+) nuevos | 6.0.1 (2022) |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- Algunas variables no tienen columnas de detalle con valores, sólo el total: se publica el total, sin desagregación.

[^datapackage]: Data Package de Tuberculosis: TBP BAAR (+) nuevos (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2023.aspx).
