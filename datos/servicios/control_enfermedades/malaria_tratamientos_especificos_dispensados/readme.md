---
type: Dataset
title: "Malaria: tratamientos específicos dispensados"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2010-2014. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/control_enfermedades/malaria_tratamientos_especificos_dispensados/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/malaria_tratamientos_especificos_dispensados/datapackage.json"
    title: "Data Package de Malaria: tratamientos específicos dispensados"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Malaria: tratamientos específicos dispensados"
  coverage:
    temporal:
      start: "2010-01-01"
      end: "2014-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/malaria_tratamientos_especificos_dispensados/datapackage.json
      sha256: 2a6b7ff57d230496b7fe8c290b8875b6cdb9b5887e1857db2671d4759a518434
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/malaria_tratamientos_especificos_dispensados/datapackage.json
      sha256: 2a6b7ff57d230496b7fe8c290b8875b6cdb9b5887e1857db2671d4759a518434
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/malaria_tratamientos_especificos_dispensados/datos.parquet
      sha256: 6ed9686a2edb724ec3f381441bc41456e393422377df6e7e748d7f6d0c596de0
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 12113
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
      path: /datos/servicios/control_enfermedades/malaria_tratamientos_especificos/readme.md
---
# Malaria: tratamientos específicos dispensados

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2010-2014. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2010-2014 |
| Periodicidad | mensual |
| Municipios con registros | 126 |
| Desagregación | sexo, especie |
| Filas | 2.803 |

Valores de `especie` (especie):

- P. falciparum (2010-2013)
- P. vivax (2010-2013)

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2010 | 9.162 |
| 2011 | 4.891 |
| 2012 | 3.312 |
| 2013 | 2.941 |
| 2014 | 5.565 |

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
| `especie` | string | Especie de Plasmodium. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/malaria_tratamientos_especificos_dispensados/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/malaria_tratamientos_especificos_dispensados/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/malaria_tratamientos_especificos_dispensados/datos.parquet'
where gestion = 2014 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- Malaria: tratamientos específicos dispensados (este dataset): 2010-2014, formulario 301.
- [Malaria: tratamientos específicos entregados](../../../servicios/control_enfermedades/malaria_tratamientos_especificos/readme.md): 2015-2025, formulario 301a.

Hasta 2014 el formulario 301 cuenta los tratamientos específicos de malaria dispensados; desde 2015 el 301a cuenta, por edad, los tratamientos específicos entregados a pacientes confirmados. Consultarlos juntos como una serie supone que las dos variables cuentan lo mismo.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/control_enfermedades/malaria_tratamientos_especificos_dispensados/datos.parquet',
    'datos/servicios/control_enfermedades/malaria_tratamientos_especificos/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2010-2011 | 301 | Número de tratamientos específicos dispensados | 1.0.4 (2013) |
| 2012 | 301 | l 21.3 Número de tratamientos específicos dispensados | 1.0.4 (2013) |
| 2013 | 301 | Número de tratamientos específicos dispensados | 1.0.4 (2013) |
| 2014 | 301 | 21.3 Número de tratamientos específicos dispensados | 2.0.0 (2014) |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- Algunas variables no tienen columnas de detalle con valores, sólo el total: se publica el total, sin desagregación.

[^datapackage]: Data Package de Malaria: tratamientos específicos dispensados (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
