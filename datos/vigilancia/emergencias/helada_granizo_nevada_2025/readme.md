---
type: Dataset
title: "Helada, granizo y nevada (2025)"
description: "Eventos y personas afectadas en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2025. Fuente: SNIS, formularios 302a."
resource: "/datos/vigilancia/emergencias/helada_granizo_nevada_2025/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "emergencias"
  - "emergencia"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/emergencias/helada_granizo_nevada_2025/datapackage.json"
    title: "Data Package de Helada, granizo y nevada (2025)"
  - id: "snis-form-302a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Helada, granizo y nevada (2025)"
  coverage:
    temporal:
      start: "2025-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/emergencias/helada_granizo_nevada_2025/datapackage.json
      sha256: 2eb159a11c8df87cf92839519ad39fb8a389c2b9d5a0d6641ee933a6d69e775e
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/emergencias/helada_granizo_nevada_2025/datapackage.json
      sha256: 2eb159a11c8df87cf92839519ad39fb8a389c2b9d5a0d6641ee933a6d69e775e
      format: parquet
  distributions:
    - path: /datos/vigilancia/emergencias/helada_granizo_nevada_2025/datos.parquet
      sha256: 8edcaec699e3ffb2a579313bfeb51c7dbf06550f5894ba7e9615d185369cafe0
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 3838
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
      path: /datos/vigilancia/emergencias/helada_granizo_nevada_2010_2023/readme.md
    - predicate: skos:related
      path: /datos/vigilancia/emergencias/helada_granizo_nevada_2024/readme.md
---
# Helada, granizo y nevada (2025)

Eventos y personas afectadas en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2025. Fuente: SNIS, formularios 302a.[^datapackage][^snis-form-302a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2025 |
| Periodicidad | semanal |
| Municipios con registros | 48 |
| Desagregación | evento, medida |
| Filas | 212 |

Valores de `evento` (evento):

- granizo (2025)
- heladas (2025)
- nevada (2025)

Valores de `medida` (medida):

- eventos (2025)
- pacientes_atendidos (2025)
- personas_afectadas (2025)
- personas_fallecidas (2025)

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2025 | 12.704 |

## Cómo utilizar

Cada fila da el número de cantidad de un periodo, un municipio y una población. Para obtener un total, sume las filas: el dataset no tiene filas de total. Una combinación sin fila significa que no hubo registros. Las convenciones de tiempo, territorio y población están en el [catálogo](../../../README.md#cómo-leer-los-datos).

| Columna | Tipo | Descripción |
| --- | --- | --- |
| `gestion` | integer | Año calendario (gestión) del registro. |
| `semana` | integer | Semana epidemiológica, de 1 a 53. Va de domingo a sábado. |
| `fecha_inicio` | date | Primer día de la semana o del mes. |
| `departamento` | string | Nombre del departamento. |
| `municipio` | string | Nombre del municipio. |
| `municipio_codigo` | string | Código del municipio, 6 dígitos: departamento (2), provincia (2) y municipio (2). |
| `evento` | string | Tipo de evento. |
| `medida` | string | Qué se cuenta: eventos, personas afectadas, fallecidas, damnificadas o pacientes atendidos. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/vigilancia/emergencias/helada_granizo_nevada_2025/datos.parquet'
group by gestion order by gestion;

-- Por gestión y evento
select gestion, evento, sum(cantidad) as cantidad
from 'datos/vigilancia/emergencias/helada_granizo_nevada_2025/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/vigilancia/emergencias/helada_granizo_nevada_2025/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Helada, granizo o nevada (2010-2023)](../../../vigilancia/emergencias/helada_granizo_nevada_2010_2023/readme.md): 2010-2023, formulario 302, 302a.
- [Helada, granizo y nevada (2024)](../../../vigilancia/emergencias/helada_granizo_nevada_2024/readme.md): 2024, formulario 302a.
- Helada, granizo y nevada (2025) (este dataset): 2025, formulario 302a.

Las categorías de `evento` cambian entre estos periodos; el readme de cada uno las lista. Consultarlos juntos como una serie supone que los conjuntos de categorías de cada periodo cuentan, en total, lo mismo.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/vigilancia/emergencias/helada_granizo_nevada_2010_2023/datos.parquet',
    'datos/vigilancia/emergencias/helada_granizo_nevada_2024/datos.parquet',
    'datos/vigilancia/emergencias/helada_granizo_nevada_2025/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2025 | 302a | 02. Granizo; 03. Nevada; 05. Heladas | 7.0.1 (2026) |

[^datapackage]: Data Package de Helada, granizo y nevada (2025) (`datapackage.json`).
[^snis-form-302a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx).
