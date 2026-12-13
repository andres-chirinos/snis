---
type: Dataset
title: "Inyectable (formulario 301b)"
description: "Estudios y procedimientos realizados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 301b."
resource: "/datos/servicios/diagnostico_tratamiento/inyectables_301b/datos.parquet"
status: stable
tags:
  - "servicios"
  - "diagnostico_tratamiento"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/diagnostico_tratamiento/inyectables_301b/datapackage.json"
    title: "Data Package de Inyectable (formulario 301b)"
  - id: "snis-form-301b"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301b_2025.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301b"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Inyectable (formulario 301b)"
  coverage:
    temporal:
      start: "2024-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/diagnostico_tratamiento/inyectables_301b/datapackage.json
      sha256: 1f1e4444fb73e1eefa7b39e0890c74c821eaafc2e5b6c656b396e8fe327a3034
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/diagnostico_tratamiento/inyectables_301b/datapackage.json
      sha256: 1f1e4444fb73e1eefa7b39e0890c74c821eaafc2e5b6c656b396e8fe327a3034
      format: parquet
  distributions:
    - path: /datos/servicios/diagnostico_tratamiento/inyectables_301b/datos.parquet
      sha256: 86331ebd2c9cb1091671f3193a8efc5034999bdbd7671edd8c65455f767def64
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 17412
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
      path: /datos/servicios/diagnostico_tratamiento/inyectables/readme.md
---
# Inyectable (formulario 301b)

Estudios y procedimientos realizados en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2024-2025. Fuente: SNIS, formularios 301b.[^datapackage][^snis-form-301b]

## Qué es

| | |
| --- | --- |
| Gestiones | 2024-2025 |
| Periodicidad | mensual |
| Municipios con registros | 84 |
| Desagregación | servicio |
| Filas | 3.804 |

Valores de `servicio` (servicio):

- consulta externa (2024-2025)
- emergencia (2024-2025)
- internación (2024-2025)

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2024 | 14.951.605 |
| 2025 | 19.170.835 |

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
| `servicio` | string | Servicio que atiende o pide el estudio. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/diagnostico_tratamiento/inyectables_301b/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/diagnostico_tratamiento/inyectables_301b/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Inyectables](../../../servicios/diagnostico_tratamiento/inyectables/readme.md): 2001-2025, formulario 301, 301a.
- Inyectable (formulario 301b) (este dataset): 2024-2025, formulario 301b.

El formulario 301a registra los servicios de primer nivel y el 301b, los de segundo y tercer nivel: son registros complementarios, no partes de un total. Sumarlos supone que ninguna atención se registra en los dos.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/diagnostico_tratamiento/inyectables/datos.parquet',
    'datos/servicios/diagnostico_tratamiento/inyectables_301b/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2024-2025 | 301b | Inyectable |  |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- 301b, actividades de enfermería, 2024-2025: cada variable tiene tres columnas sin rótulo ("Sueros", "Sueros1", "Sueros2") que suman el total. El formulario 301b de 2024 tiene, en ese orden, las columnas emergencias, consulta externa e internación, y el instructivo de 2024 nombra los mismos servicios: se publican como esos servicios.

[^datapackage]: Data Package de Inyectable (formulario 301b) (`datapackage.json`).
[^snis-form-301b]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301b (https://estadisticas.minsalud.gob.bo/Reportes/Form_301b_2025.aspx).
