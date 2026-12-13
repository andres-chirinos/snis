---
type: Dataset
title: "Partos atendidos por personal de salud calificado"
description: "Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a."
resource: "/datos/servicios/salud_materna_neonatal/partos_atendidos_por_personal_de_salud_calificado/datos.parquet"
status: stable
tags:
  - "servicios"
  - "salud_materna_neonatal"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/salud_materna_neonatal/partos_atendidos_por_personal_de_salud_calificado/datapackage.json"
    title: "Data Package de Partos atendidos por personal de salud calificado"
  - id: "snis-form-301a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Partos atendidos por personal de salud calificado"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/salud_materna_neonatal/partos_atendidos_por_personal_de_salud_calificado/datapackage.json
      sha256: 12dc55148c65258a802ce90372610b3132ab689da5dbf8d230ae28d8c87c8fd0
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/salud_materna_neonatal/partos_atendidos_por_personal_de_salud_calificado/datapackage.json
      sha256: 12dc55148c65258a802ce90372610b3132ab689da5dbf8d230ae28d8c87c8fd0
      format: parquet
  distributions:
    - path: /datos/servicios/salud_materna_neonatal/partos_atendidos_por_personal_de_salud_calificado/datos.parquet
      sha256: e81a36a849f6ea911c5bcee121a43d240176436ce1c15428fada9f0d530eb677
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 118229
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
      path: /datos/servicios/salud_materna_neonatal/partos_atendidos_por_personal_de_salud/readme.md
    - predicate: skos:related
      path: /datos/servicios/salud_materna_neonatal/partos_atendidos_por_proveedor_calificado/readme.md
---
# Partos atendidos por personal de salud calificado

Atenciones y nacimientos registrados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 301a.[^datapackage][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | mensual |
| Municipios con registros | 343 |
| Desagregación | edad, lugar |
| Filas | 46.243 |

Valores de `lugar` (lugar):

- domicilio (2015-2025)
- servicio (2015-2025)

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2024 | <10, 10-14, 15-19, 20-34, 35-49, 50+ |
| 2025 | 10-14, 15-19, 20-34, 35-49, 50+ |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2015 | 46.549 |
| 2016 | 39.139 |
| 2017 | 35.350 |
| 2018 | 32.770 |
| 2019 | 33.307 |
| 2020 | 32.459 |
| 2021 | 40.638 |
| 2022 | 33.002 |
| 2023 | 29.428 |
| 2024 | 30.305 |
| 2025 | 28.445 |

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
| `edad_desde` | number | Edad mínima de la banda, en años (6 meses = 0,5). |
| `edad_hasta` | number | Edad máxima de la banda, en años, sin incluir. Vacía si la banda no tiene límite. |
| `edad_grupo` | string | Banda de edad en texto corto: "<6m" (menos de 6 meses), "1-4", "60+". |
| `lugar` | string | Dónde ocurrió la atención o el evento: dentro o fuera del establecimiento; servicio o domicilio. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/salud_materna_neonatal/partos_atendidos_por_personal_de_salud_calificado/datos.parquet'
group by gestion order by gestion;

-- Por gestión y edad_grupo
select gestion, edad_grupo, sum(cantidad) as cantidad
from 'datos/servicios/salud_materna_neonatal/partos_atendidos_por_personal_de_salud_calificado/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/salud_materna_neonatal/partos_atendidos_por_personal_de_salud_calificado/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Partos atendidos por personal de salud](../../../servicios/salud_materna_neonatal/partos_atendidos_por_personal_de_salud/readme.md): 2001-2014, formulario 301.
- Partos atendidos por personal de salud calificado (este dataset): 2015-2025, formulario 301a.
- [Partos atendidos por proveedor calificado](../../../servicios/salud_materna_neonatal/partos_atendidos_por_proveedor_calificado/readme.md): 2015-2025, formulario 301a.

Hasta 2014 el formulario 301 cuenta los partos atendidos por personal de salud; desde 2015 el 301a separa proveedor calificado (médicos) y personal de salud calificado (enfermería), según su instructivo. Consultarlos juntos como una serie supone que los dos grupos de 2015 suman lo mismo que "personal de salud".

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/salud_materna_neonatal/partos_atendidos_por_personal_de_salud/datos.parquet',
    'datos/servicios/salud_materna_neonatal/partos_atendidos_por_personal_de_salud_calificado/datos.parquet',
    'datos/servicios/salud_materna_neonatal/partos_atendidos_por_proveedor_calificado/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2015 | 301a | Partos atendidos por personal de salud calificado | 3.0.1 (2016) |
| 2016 | 301a | Partos atendidos por personal de salud calificado | 3.0.2 (2016) |
| 2017 | 301a | Partos atendidos por personal de salud calificado | 4.0.0 (2018) |
| 2018 | 301a | Partos atendidos por personal de salud calificado | 4.0.1 (2018) |
| 2019-2020 | 301a | Partos atendidos por personal de salud calificado | 5.0.1 (2020) |
| 2021 | 301a | Partos atendidos por personal de salud calificado | 6.0.0 (2021) |
| 2022-2023 | 301a | Partos atendidos por personal de salud calificado | 6.0.1 (2022) |
| 2024-2025 | 301a | Partos atendidos por personal de salud calificado | 7.0.1 (2026) |

[^datapackage]: Data Package de Partos atendidos por personal de salud calificado (`datapackage.json`).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
