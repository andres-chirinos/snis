---
type: Dataset
title: "Nacidos muertos con peso menor a 2500 g"
description: "Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2025. Fuente: SNIS, formularios 301, 301a."
resource: "/datos/servicios/salud_materna_neonatal/nacidos_muertos_con_peso_menor_a_2500g/datos.parquet"
status: stable
tags:
  - "servicios"
  - "salud_materna_neonatal"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/salud_materna_neonatal/nacidos_muertos_con_peso_menor_a_2500g/datapackage.json"
    title: "Data Package de Nacidos muertos con peso menor a 2500 g"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Nacidos muertos con peso menor a 2500 g"
  coverage:
    temporal:
      start: "2001-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/salud_materna_neonatal/nacidos_muertos_con_peso_menor_a_2500g/datapackage.json
      sha256: b3f3940149734b46354397330ef620884030faf0a59210a26b901c88f3654bee
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/salud_materna_neonatal/nacidos_muertos_con_peso_menor_a_2500g/datapackage.json
      sha256: b3f3940149734b46354397330ef620884030faf0a59210a26b901c88f3654bee
      format: parquet
  distributions:
    - path: /datos/servicios/salud_materna_neonatal/nacidos_muertos_con_peso_menor_a_2500g/datos.parquet
      sha256: 7e27a49b847e63559ac5f390491dcf9ad931503d2e0231a8399eb138ed39223a
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 35775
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
# Nacidos muertos con peso menor a 2500 g

Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2001-2025. Fuente: SNIS, formularios 301, 301a.[^datapackage][^snis-form-301][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2001-2025 |
| Periodicidad | mensual |
| Municipios con registros | 313 |
| Desagregación | lugar |
| Filas | 9.999 |

Valores de `lugar` (lugar):

- servicio (2001-2025)
- domicilio (2008-2025)

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2001 | 1.568 |
| 2002 | 1.543 |
| 2003 | 1.383 |
| 2004 | 1.309 |
| 2005 | 1.327 |
| 2006 | 1.249 |
| 2007 | 1.144 |
| 2008 | 1.238 |
| 2009 | 1.528 |
| 2010 | 1.445 |
| 2011 | 1.236 |
| 2012 | 1.150 |
| 2013 | 1.267 |
| 2014 | 1.221 |
| 2015 | 1.603 |
| 2016 | 1.355 |
| 2017 | 1.687 |
| 2018 | 1.205 |
| 2019 | 1.506 |
| 2020 | 1.270 |
| 2021 | 1.489 |
| 2022 | 1.912 |
| 2023 | 2.026 |
| 2024 | 1.022 |
| 2025 | 1.688 |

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
from 'datos/servicios/salud_materna_neonatal/nacidos_muertos_con_peso_menor_a_2500g/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/salud_materna_neonatal/nacidos_muertos_con_peso_menor_a_2500g/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2001-2007 | 301 | Nacidos muertos con peso menor a 2500g |  |
| 2008-2009 | 301 | Nacidos muertos con peso menor a 2500 g; Nacidos muertos con peso menor a 2500g | 1.0.4 (2013) |
| 2010-2013 | 301 | Nacidos muertos con peso menor a 2500 g.; Nacidos muertos con peso menor a 2500g | 1.0.4 (2013) |
| 2014 | 301 | 11.6 Nacidos muertos con peso menor a 2500g; 12.5 Nacidos muertos con peso menor a 2500 g. | 2.0.0 (2014) |
| 2015 | 301a | Nacidos muertos con peso menor a 2500g | 3.0.1 (2016) |
| 2016 | 301a | Nacidos muertos con peso menor a 2500g | 3.0.2 (2016) |
| 2017 | 301a | Nacidos muertos con peso menor a 2500g | 4.0.0 (2018) |
| 2018 | 301a | Nacidos muertos con peso menor a 2500g | 4.0.1 (2018) |
| 2019-2020 | 301a | Nacidos muertos con peso menor a 2500g | 5.0.1 (2020) |
| 2021 | 301a | Nacidos muertos con peso menor a 2500g | 6.0.0 (2021) |
| 2022-2023 | 301a | Nacidos muertos con peso menor a 2500g | 6.0.1 (2022) |
| 2024-2025 | 301a | 10. Nacidos muertos con peso menor a 2500g | 7.0.1 (2026) |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- Algunas variables no tienen columnas de detalle con valores, sólo el total: se publica el total, sin desagregación.

[^datapackage]: Data Package de Nacidos muertos con peso menor a 2500 g (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
