---
type: Dataset
title: "Envenenamiento por arácnidos y otros animales ponzoñosos"
description: "Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 302a."
resource: "/datos/vigilancia/casos/envenenamiento_aracnidos/datos.parquet"
status: stable
tags:
  - "vigilancia"
  - "casos"
  - "lesiones por animales"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/vigilancia/casos/envenenamiento_aracnidos/datapackage.json"
    title: "Data Package de Envenenamiento por arácnidos y otros animales ponzoñosos"
  - id: "snis-form-302a"
    resource: "https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx"
    title: "SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a"
generated:
  by: "process:construccion/p05_documentacion.py"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  labels:
    pref_label:
      es: "Envenenamiento por arácnidos y otros animales ponzoñosos"
  coverage:
    temporal:
      start: "2015-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1W"
  metadata:
    - standard: datapackage/2.0
      path: /datos/vigilancia/casos/envenenamiento_aracnidos/datapackage.json
      sha256: 2137410966cf707000df834273925e1fe8373952786d3f85c6847e10a3792ff8
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/vigilancia/casos/envenenamiento_aracnidos/datapackage.json
      sha256: 2137410966cf707000df834273925e1fe8373952786d3f85c6847e10a3792ff8
      format: parquet
  distributions:
    - path: /datos/vigilancia/casos/envenenamiento_aracnidos/datos.parquet
      sha256: 55369da13cc63f531d67ee42fb14af642842c1274839670a35504a2af088e168
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 173579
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
# Envenenamiento por arácnidos y otros animales ponzoñosos

Personas atendidas con este diagnóstico en los establecimientos de salud de Bolivia, por semana y municipio, en las gestiones 2015-2025. Fuente: SNIS, formularios 302a.[^datapackage][^snis-form-302a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2015-2025 |
| Periodicidad | semanal |
| Municipios con registros | 320 |
| Desagregación | sexo, edad |
| Filas | 51.019 |

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2015-2025 | <6m, 6-11m, 1-4, 5-9, 10-14, 15-19, 20-39, 40-49, 50-59, 60+ |

Total por gestión:

| Gestión | Casos |
| ---: | ---: |
| 2015 | 4.139 |
| 2016 | 4.342 |
| 2017 | 5.229 |
| 2018 | 6.092 |
| 2019 | 6.194 |
| 2020 | 4.619 |
| 2021 | 3.924 |
| 2022 | 4.570 |
| 2023 | 7.581 |
| 2024 | 8.471 |
| 2025 | 8.975 |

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
| `sexo` | string | mujer u hombre. |
| `edad_desde` | number | Edad mínima de la banda, en años (6 meses = 0,5). |
| `edad_hasta` | number | Edad máxima de la banda, en años, sin incluir. Vacía si la banda no tiene límite. |
| `edad_grupo` | string | Banda de edad en texto corto: "<6m" (menos de 6 meses), "1-4", "60+". |
| `casos` | integer | Número de casos en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(casos) as casos
from 'datos/vigilancia/casos/envenenamiento_aracnidos/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(casos) as casos
from 'datos/vigilancia/casos/envenenamiento_aracnidos/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(casos) as casos
from 'datos/vigilancia/casos/envenenamiento_aracnidos/datos.parquet'
where gestion = 2025 group by all order by casos desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador. Los códigos CIE-10 son las categorías de 3 caracteres de los diagnósticos que esas reglas cuentan; los códigos completos están en `datapackage.json` (`snis.procedencia`).

| Gestiones | Formulario | Variable del tablero | SOAPS | CIE-10 |
| --- | --- | --- | --- | --- |
| 2015 | 302a | N° de personas con picadura de animales ponzoñosos | 3.0.1 (2016) | T63 W57 X25 |
| 2016 | 302a | N° de personas con picadura de animales ponzoñosos | 3.0.2 (2016) | T63 W57 X25 |
| 2017 | 302a | N° de personas con picadura de animales ponzoñosos | 4.0.0 (2018) | T63 W57 X25 |
| 2018 | 302a | N° de personas con picadura de animales ponzoñosos | 4.0.1 (2018) | T63 W57 X25 |
| 2019 | 302a | N° de personas con picadura de animales ponzoñosos | 5.0.1 (2020) | T63 W57 X25 |
| 2020-2023 | 302a | N° de personas con envenenamiento por arácnidos | 7.0.1 (2026) | T63 W57 X25 |
| 2024-2025 | 302a | 6. N° de personas con envenenamiento por arácnidos | 7.0.1 (2026) | T63 W57 X25 |

[^datapackage]: Data Package de Envenenamiento por arácnidos y otros animales ponzoñosos (`datapackage.json`).
[^snis-form-302a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 302a (https://estadisticas.minsalud.gob.bo/Reportes_Vigilancia/Form_Vigi_2025_302a.aspx).
