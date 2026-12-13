---
type: Dataset
title: "Lactancia materna (2015-2025)"
description: "Atenciones registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/nutricion/lactancia_materna_2015_2025/datos.parquet"
status: stable
tags:
  - "servicios"
  - "nutricion"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/nutricion/lactancia_materna_2015_2025/datapackage.json"
    title: "Data Package de Lactancia materna (2015-2025)"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Lactancia materna (2015-2025)"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/nutricion/lactancia_materna_2015_2025/datapackage.json
      sha256: a2d56d78337d10aab33c66bd5fa9215f0502453d043174c7417875a71d722f2b
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/nutricion/lactancia_materna_2015_2025/datapackage.json
      sha256: a2d56d78337d10aab33c66bd5fa9215f0502453d043174c7417875a71d722f2b
      format: parquet
  distributions:
    - path: /datos/servicios/nutricion/lactancia_materna_2015_2025/datos.parquet
      sha256: bc30202c74869abdad5a95da0661d503210f341fcc52c15898da51c9c4736f09
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 146124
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
      path: /datos/servicios/nutricion/lactancia_materna_2007_2008/readme.md
---
# Lactancia materna (2015-2025)

Atenciones registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | mensual |
| Municipios con registros | 343 |
| Desagregación | tipo |
| Filas | 78.282 |

Valores de `tipo` (tipo):

- exclusiva (2015-2025)
- inmediata (2015-2025)

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 257.081 |
| 2016 | 240.310 |
| 2017 | 248.418 |
| 2018 | 242.547 |
| 2019 | 224.596 |
| 2020 | 189.868 |
| 2021 | 194.732 |
| 2022 | 198.119 |
| 2023 | 199.276 |
| 2024 | 193.468 |
| 2025 | 185.434 |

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
| `tipo` | string | Tipo. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/nutricion/lactancia_materna_2015_2025/datos.parquet'
group by gestion order by gestion;

-- Por gestión y tipo
select gestion, tipo, sum(cantidad) as cantidad
from 'datos/servicios/nutricion/lactancia_materna_2015_2025/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/nutricion/lactancia_materna_2015_2025/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Lactancia materna (2007-2008)](../../../servicios/nutricion/lactancia_materna_2007_2008/readme.md): 2007-2008, formulario 301.
- Lactancia materna (2015-2025) (este dataset): 2015-2025, formulario 301a.

Las categorías de `tipo` cambian entre estos periodos; el readme de cada uno las lista. Consultarlos juntos como una serie supone que los conjuntos de categorías de cada periodo cuentan, en total, lo mismo.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/nutricion/lactancia_materna_2007_2008/datos.parquet',
    'datos/servicios/nutricion/lactancia_materna_2015_2025/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015 | 301a | Niñas(os) RN con lactancia materna inmediata; Niñas(os) de 6 meses con lactancia materna exclusiva | 3.0.1 (2016) |
| 2016 | 301a | Niñas(os) RN con lactancia materna inmediata; Niñas(os) de 6 meses con lactancia materna exclusiva | 3.0.2 (2016) |
| 2017 | 301a | Niñas(os) RN con lactancia materna inmediata; Niñas(os) de 6 meses con lactancia materna exclusiva | 4.0.0 (2018) |
| 2018 | 301a | Niñas(os) RN con lactancia materna inmediata; Niñas(os) de 6 meses con lactancia materna exclusiva | 4.0.1 (2018) |
| 2019-2020 | 301a | Niñas(os) RN con lactancia materna inmediata; Niñas(os) de 6 meses con lactancia materna exclusiva | 5.0.1 (2020) |
| 2021 | 301a | Niñas(os) RN con lactancia materna inmediata; Niñas(os) de 6 meses con lactancia materna exclusiva | 6.0.0 (2021) |
| 2022-2023 | 301a | Niñas(os) RN con lactancia materna inmediata; Niñas(os) de 6 meses con lactancia materna exclusiva | 6.0.1 (2022) |
| 2024-2025 | 301a | Niñas(os) RN con lactancia materna inmediata; Niñas(os) de 6 meses con lactancia materna exclusiva | 7.0.1 (2026) |

[^datapackage]: Data Package de Lactancia materna (2015-2025) (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
