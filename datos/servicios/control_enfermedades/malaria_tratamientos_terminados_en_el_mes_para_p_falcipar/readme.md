---
type: Dataset
title: "Malaria: tratamientos terminados en el mes para p.falcipar"
description: "Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2004. Fuente: SNIS, formularios 301."
resource: "/datos/servicios/control_enfermedades/malaria_tratamientos_terminados_en_el_mes_para_p_falcipar/datos.parquet"
status: stable
tags:
  - "servicios"
  - "control_enfermedades"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/control_enfermedades/malaria_tratamientos_terminados_en_el_mes_para_p_falcipar/datapackage.json"
    title: "Data Package de Malaria: tratamientos terminados en el mes para p.falcipar"
  - id: "snis-form-301"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2001.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Malaria: tratamientos terminados en el mes para p.falcipar"
  coverage:
    temporal:
      start: "2004-01-01"
      end: "2004-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/control_enfermedades/malaria_tratamientos_terminados_en_el_mes_para_p_falcipar/datapackage.json
      sha256: 13314489770bfc0764cf64710934799ddb361a24f7e6f4c8e2ce228ce5072ee8
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/control_enfermedades/malaria_tratamientos_terminados_en_el_mes_para_p_falcipar/datapackage.json
      sha256: 13314489770bfc0764cf64710934799ddb361a24f7e6f4c8e2ce228ce5072ee8
      format: parquet
  distributions:
    - path: /datos/servicios/control_enfermedades/malaria_tratamientos_terminados_en_el_mes_para_p_falcipar/datos.parquet
      sha256: 6052f01b4b119bf27cd535789bbdfcac55d9dfe79ff1880b42dc0aa4403d993e
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 2216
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
      path: /datos/servicios/control_enfermedades/malaria_tratamientos_terminados_en_el_mes/readme.md
    - predicate: skos:related
      path: /datos/servicios/control_enfermedades/malaria_tratamientos_terminados_en_el_mes_para_p_vivax/readme.md
---
# Malaria: tratamientos terminados en el mes para p.falcipar

Registros en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2004. Fuente: SNIS, formularios 301.[^datapackage][^snis-form-301]

## Qué es

| | |
| --- | --- |
| Gestiones | 2004 |
| Periodicidad | mensual |
| Municipios con registros | 23 |
| Desagregación |  |
| Filas | 94 |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2004 | 543 |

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
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/malaria_tratamientos_terminados_en_el_mes_para_p_falcipar/datos.parquet'
group by gestion order by gestion;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/control_enfermedades/malaria_tratamientos_terminados_en_el_mes_para_p_falcipar/datos.parquet'
where gestion = 2004 group by all order by cantidad desc;
```

## Datasets relacionados

Estos datasets cuentan algo parecido con otras categorías, otra definición, otro nombre u otro formulario. El repositorio no los une.

- [Malaria: tratamientos terminados en el mes](../../../servicios/control_enfermedades/malaria_tratamientos_terminados_en_el_mes/readme.md): 2001-2003, formulario 301.
- Malaria: tratamientos terminados en el mes para p.falcipar (este dataset): 2004, formulario 301.
- [Malaria: tratamientos terminados en el mes para p.vivax](../../../servicios/control_enfermedades/malaria_tratamientos_terminados_en_el_mes_para_p_vivax/readme.md): 2004, formulario 301.

Los tratamientos de malaria terminados se cuentan en total (2001-2003) y por especie (2004). Consultarlos juntos como una serie supone que las dos especies suman todos los tratamientos terminados.

Para consultarlos juntos, con ese supuesto:

```sql
select gestion, sum(cantidad) as cantidad
from read_parquet([
    'datos/servicios/control_enfermedades/malaria_tratamientos_terminados_en_el_mes/datos.parquet',
    'datos/servicios/control_enfermedades/malaria_tratamientos_terminados_en_el_mes_para_p_falcipar/datos.parquet',
    'datos/servicios/control_enfermedades/malaria_tratamientos_terminados_en_el_mes_para_p_vivax/datos.parquet'
], union_by_name = true)
group by gestion order by gestion;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2004 | 301 | Tratamientos terminados en el mes para P.Falcipar |  |

[^datapackage]: Data Package de Malaria: tratamientos terminados en el mes para p.falcipar (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2001.aspx).
