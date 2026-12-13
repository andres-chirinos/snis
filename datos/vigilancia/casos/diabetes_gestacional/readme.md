---
type: Dataset
title: "Diabetes gestacional"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2018, 2020-2025. Fuente: SNIS, formularios 302b."
resource: "/datos/vigilancia/casos/diabetes_gestacional/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "enfermedad no transmisible"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/diabetes_gestacional/datapackage.json"
    title: "Data Package de Diabetes gestacional"
  - id: "snis-form-302b"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302b.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302b"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Diabetes gestacional"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/diabetes_gestacional/datapackage.json
      sha256: 2ddae8ee5d67031ab918bd7e2d51208d47ac4aded4729310d85bf5ce9b7fb16c
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/diabetes_gestacional/datapackage.json
      sha256: 2ddae8ee5d67031ab918bd7e2d51208d47ac4aded4729310d85bf5ce9b7fb16c
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/diabetes_gestacional/datos.parquet
      sha256: 4226ba18b7f139a7f490bf1490003cef0d4762f17f063722f6957895867f2ac1
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 20489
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
# Diabetes gestacional

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2015-2018, 2020-2025. Fuente: SNIS, formularios 302b.[^datapackage][^snis-form-302b]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2018, 2020-2025 |
| Periodicidad | mensual |
| Municipios con registros | 198 |
| Desagregación | sexo, edad, nuevo o repetido |
| Filas | 4.744 |

Valores de `caso` (nuevo o repetido):

- nuevo (2015-2018, 2020-2025)
- repetido (2015-2018, 2020-2025)

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2015-2018 | 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |
| 2020-2025 | 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2015 | 1.919 |
| 2016 | 1.635 |
| 2017 | 1.101 |
| 2018 | 957 |
| 2020 | 690 |
| 2021 | 1.001 |
| 2022 | 1.551 |
| 2023 | 2.480 |
| 2024 | 1.988 |
| 2025 | 1.964 |

### Advertencias

- Una sola fila tiene 810 casos en mujeres de 60 años y más (Santa Rosa, septiembre de 2015): es un tercio de esa categoría. El código de la variable es O24.9 (diabetes en el embarazo, no especificada); también hay muchos casos en mujeres de 50 a 59 años.
- Registros implausibles: hay filas con una población que la definición excluye. Se publican tal como se registraron; pueden ser errores de registro o de codificación. Están en la tabla "Registros implausibles".

### Registros implausibles

| Sexo | Edad | Casos | % del total | Gestiones | Municipios |
| --- | --- | ---: | ---: | --- | ---: |
| hombre | 10-14 | 5 | 0,03% | 2021-2022 | 4 |
| hombre | 15-19 | 7 | 0,05% | 2022 | 1 |
| hombre | 40-49 | 1 | 0,01% | 2024 | 1 |
| mujer | 60+ | 2.601 | 17,02% | 2015-2018, 2020-2025 | 132 |

Para excluirlos:

```sql
select gestion, sum(casos) as casos
from 'datos/vigilancia/casos/diabetes_gestacional/datos.parquet'
where not coalesce((sexo = 'hombre' and edad_grupo = '10-14')
    or (sexo = 'hombre' and edad_grupo = '15-19')
    or (sexo = 'hombre' and edad_grupo = '40-49')
    or (sexo = 'mujer' and edad_grupo = '60+'), false)
group by gestion order by gestion;
```

## Cómo utilizar

Cada fila da el número de casos de un periodo, un municipio y una población. Para obtener un total, sume las filas: el dataset no tiene filas de total. Una combinación sin fila significa que no hubo registros. Las convenciones de tiempo, territorio y población están en el [catálogo](../../../README.md#cómo-leer-los-datos).

| Columna | Tipo | Descripción |
| --- | --- | --- |
| `gestion` | integer | Año calendario (gestión) del registro. |
| `mes` | integer | Mes, de 1 a 12. |
| `fecha_inicio` | date | Primer día de la semana o del mes. |
| `departamento` | string | Nombre del departamento. |
| `municipio` | string | Nombre del municipio. |
| `municipio_codigo` | string | Código del municipio, 6 dígitos: departamento (2), provincia (2) y municipio (2). |
| `sexo` | string | mujer u hombre. |
| `edad_desde` | number | Edad mínima de la banda, en años (6 meses = 0,5). |
| `edad_hasta` | number | Edad máxima de la banda, en años, sin incluir. Vacía si la banda no tiene límite. |
| `edad_grupo` | string | Banda de edad en texto corto: "<6m" (menos de 6 meses), "1-4", "60+". |
| `caso` | string | nuevo, repetido, seguimiento o primera, como lo registra el formulario. |
| `casos` | integer | Número de casos en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(casos) as casos
from 'datos/vigilancia/casos/diabetes_gestacional/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(casos) as casos
from 'datos/vigilancia/casos/diabetes_gestacional/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/diabetes_gestacional/datos.parquet'
where gestion = 2025 group by all order by casos desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador. Los códigos CIE-10 son las categorías de 3 caracteres de los diagnósticos que esas reglas cuentan; los códigos completos están en `datapackage.json` (`snis.procedencia`).

| Gestiones | Formulario | Variable del tablero | SOAPS | CIE-10 |
| --- | --- | --- | --- | --- |
| 2015 | 302b | Diabetes Gestacional | 3.0.1 (2016) | O24 |
| 2016 | 302b | Diabetes Gestacional | 3.0.2 (2016) | O24 |
| 2017 | 302b | Diabetes Gestacional | 4.0.0 (2018) | O24 |
| 2018 | 302b | Diabetes Gestacional | 4.0.1 (2018) | O24 |
| 2020 | 302b | Diabetes Gestacional | 5.0.1 (2020) | O24 |
| 2021 | 302b | Diabetes Gestacional | 6.0.0 (2021) | O24 |
| 2022-2023 | 302b | Diabetes Gestacional | 6.0.1 (2022) | O24 |
| 2024-2025 | 302b | Diabetes Gestacional | 7.0.1 (2026) | O24 |

[^datapackage]: Data Package de Diabetes gestacional (`datapackage.json`).
[^snis-form-302b]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302b (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302b.aspx).
