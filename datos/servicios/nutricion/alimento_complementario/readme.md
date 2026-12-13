---
type: Dataset
title: "Personas que recibieron alimento complementario"
description: "Atenciones registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2009-2025. Fuente: SNIS, formularios 301, 301a."
resource: "/datos/servicios/nutricion/alimento_complementario/datos.parquet"
status: stable
tags:
  - "servicios"
  - "nutricion"
  - "TLP:CLEAR"
sources:
  - id: "datapackage"
    resource: "/datos/servicios/nutricion/alimento_complementario/datapackage.json"
    title: "Data Package de Personas que recibieron alimento complementario"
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
      es: "Personas que recibieron alimento complementario"
  coverage:
    temporal:
      start: "2009-01-01"
      end: "2025-12-31"
      accrual_periodicity: "P1M"
  metadata:
    - standard: datapackage/2.0
      path: /datos/servicios/nutricion/alimento_complementario/datapackage.json
      sha256: 5e55be416f38983e6bd00198d4dc7e70646b2541d76352376003d1f37a1e87bd
      publisher:
        name: "Ministerio de Salud y Deportes de Bolivia (SNIS)"
        ref: "https://snis.minsalud.gob.bo/"
  contracts:
    - standard: tableschema/datapackage
      path: /datos/servicios/nutricion/alimento_complementario/datapackage.json
      sha256: 5e55be416f38983e6bd00198d4dc7e70646b2541d76352376003d1f37a1e87bd
      format: parquet
  distributions:
    - path: /datos/servicios/nutricion/alimento_complementario/datos.parquet
      sha256: 0d07dbfdb236bb02cb8a434ede5da0fa80e49fbed1a63c684bd6839d6e8f7ac2
      format: parquet
      media_type: application/vnd.apache.parquet
      byte_size: 410279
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
# Personas que recibieron alimento complementario

Atenciones registradas en los establecimientos de salud de Bolivia, por mes y municipio, en las gestiones 2009-2025. Fuente: SNIS, formularios 301, 301a.[^datapackage][^snis-form-301][^snis-form-301a]

## Qué es

| | |
| --- | --- |
| Gestiones | 2009-2025 |
| Periodicidad | mensual |
| Municipios con registros | 344 |
| Desagregación | sexo, edad, embarazo o puerperio |
| Filas | 139.140 |

Valores de `condicion` (embarazo o puerperio):

- embarazada (2024-2025)
- puerpera (2024-2025)

Bandas de edad (`edad_grupo`) por gestión:

| Gestiones | Bandas |
| --- | --- |
| 2009-2010 | 6m-1 |
| 2015-2016 | <1, 1 |
| 2017-2025 | <1, 1, 60+ |

Total por gestión:

| Gestión | Cantidad |
| ---: | ---: |
| 2009 | 591.812 |
| 2010 | 567.506 |
| 2011 | 668.093 |
| 2012 | 859.704 |
| 2013 | 1.014.579 |
| 2014 | 1.101.818 |
| 2015 | 1.052.228 |
| 2016 | 1.079.024 |
| 2017 | 2.643.638 |
| 2018 | 3.281.898 |
| 2019 | 3.083.265 |
| 2020 | 2.503.558 |
| 2021 | 2.545.406 |
| 2022 | 2.953.980 |
| 2023 | 3.321.541 |
| 2024 | 3.475.767 |
| 2025 | 3.322.912 |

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
| `edad_desde` | number | Edad mínima de la banda, en años (6 meses = 0,5). |
| `edad_hasta` | number | Edad máxima de la banda, en años, sin incluir. Vacía si la banda no tiene límite. |
| `edad_grupo` | string | Banda de edad en texto corto: "<6m" (menos de 6 meses), "1-4", "60+". |
| `condicion` | string | embarazada o puerpera. |
| `cantidad` | integer | Número de cantidad en la fila. |

Consultas con [duckdb](https://duckdb.org), desde la raíz del repositorio:

```sql
-- Total por gestión
select gestion, sum(cantidad) as cantidad
from 'datos/servicios/nutricion/alimento_complementario/datos.parquet'
group by gestion order by gestion;

-- Por gestión y sexo
select gestion, sexo, sum(cantidad) as cantidad
from 'datos/servicios/nutricion/alimento_complementario/datos.parquet'
group by all order by all;

-- Por departamento en la última gestión
select departamento, sum(cantidad) as cantidad
from 'datos/servicios/nutricion/alimento_complementario/datos.parquet'
where gestion = 2025 group by all order by cantidad desc;
```

## De dónde viene

Los datos vienen de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes. Fueron descargados en [`descarga/`](../../../../descarga/) y procesados con el código de [`construccion/`](../../../../construccion/). La versión de SOAPS es la del software del SNIS cuyas reglas describen la variable, con el año de su instalador.

| Gestiones | Formulario | Variable del tablero | SOAPS |
| --- | --- | --- | --- |
| 2009 | 301 | Niños (as) 6 a 23 meses que reciben Alimento complementario: Nutribebé | 1.0.4 (2013) |
| 2010 | 301 | Niños (as) de 6 m. a menores de 2 años que reciben alimento complementario Nutribebé | 1.0.4 (2013) |
| 2011-2013 | 301 | Niños (as) de 6 m. a menores de años que reciben alimento complementario (Nutribebé) | 1.0.4 (2013) |
| 2014 | 301 | 8.9 Niños (as) de 6 m. a menores de años que reciben alimento complementario (Nutribebé) | 2.0.0 (2014) |
| 2015 | 301a | Niñas(os) de 1 año que reciben alimento complementario; Niñas(os) menores de 1 año que reciben alimento complementario | 3.0.1 (2016) |
| 2016 | 301a | Niñas(os) de 1 año que reciben alimento complementario; Niñas(os) menores de 1 año que reciben alimento complementario | 3.0.2 (2016) |
| 2017 | 301a | Adultos(as) mayores de 60 años que reciben Complemento Nutricional; Niñas(os) de 1 año que reciben alimento complementario; Niñas(os) menores de 1 año que reciben alimento complementario | 4.0.0 (2018) |
| 2018 | 301a | Adultos(as) mayores de 60 años que reciben Complemento Nutricional; Niñas(os) de 1 año que reciben alimento complementario; Niñas(os) menores de 1 año que reciben alimento complementario | 4.0.1 (2018) |
| 2019-2020 | 301a | Adultos(as) mayores de 60 años que reciben Complemento Nutricional; Niñas(os) de 1 año que reciben alimento complementario; Niñas(os) menores de 1 año que reciben alimento complementario | 5.0.1 (2020) |
| 2021 | 301a | Adultos(as) mayores de 60 años que reciben Complemento Nutricional; Niñas(os) de 1 año que reciben alimento complementario; Niñas(os) menores de 1 año que reciben alimento complementario | 6.0.0 (2021) |
| 2022-2023 | 301a | Adultos(as) mayores de 60 años que reciben Complemento Nutricional; Niñas(os) de 1 año que reciben alimento complementario; Niñas(os) menores de 1 año que reciben alimento complementario | 6.0.1 (2022) |
| 2024-2025 | 301a | Adultos(as) mayores de 60 años que reciben Complemento Nutricional; Mujeres embarazadas que reciben Alimento Complementario Nutri Mamá; Mujeres en periodo de lactancia que reciben Alimento Complementario Nutri Mamá; Niñas(os) de 1 año que reciben alimento complementario; Niñas(os) menores de 1 año que reciben alimento complementario | 7.0.1 (2026) |

Correcciones de rótulos aplicadas (el encabezado del tablero no describía sus columnas):

- Algunas variables no tienen columnas de detalle con valores, sólo el total: se publica el total, sin desagregación.

[^datapackage]: Data Package de Personas que recibieron alimento complementario (`datapackage.json`).
[^snis-form-301]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301 (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2014_2.aspx).
[^snis-form-301a]: SNIS, Ministerio de Salud y Deportes de Bolivia, formulario 301a (https://estadisticas.minsalud.gob.bo/Reportes/Form_301_2025.aspx).
