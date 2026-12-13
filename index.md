---
okf_version: "0.3"
title: "Estadísticas del SNIS de Bolivia (2001-2025)"
description: "Catálogo ODKN/OKF v0.3 de 601 datasets de vigilancia epidemiológica y producción de servicios del Sistema Nacional de Información en Salud (SNIS) de Bolivia."
x-odkn:
  base_uri: https://github.com/andres-chirinos/snis/
  tlp_ceiling: TLP:CLEAR
  trust_policy: gradual
  prefixes:
    dct: http://purl.org/dc/terms/
    dcat: http://www.w3.org/ns/dcat#
    skos: http://www.w3.org/2004/02/skos/core#
    wd: http://www.wikidata.org/entity/
    snis: https://estadisticas.minsalud.gob.bo/
  type_map:
    Classification: data
    Crosswalk: data
---

# Estadísticas del SNIS de Bolivia (2001-2025)

Catálogo ODKN v0.4 / OKF v0.3 de 601 datasets municipales del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes de Bolivia, organizados con divulgación progresiva por dominio, clasificación, variables canónicas y reglas metodológicas.

## Visión General y Catálogo

* [Estadísticas del SNIS de Bolivia](README.md) - Introducción, ejemplo rápido con DuckDB, estructura del repositorio y formato ODKN/OKF v0.3.
* [Índice de datos](datos/index.md) - Punto de entrada progresivo hacia los dominios y clasificaciones de los 601 datasets.
* [Catálogo completo de datos](datos/README.md) - Listado detallado de los 601 datasets, gestiones, desagregación y convenciones de lectura.
* [Catálogo plano (llms.txt)](llms.txt) - Índice plano para descubrimiento rápido por agentes y clientes automatizados.
* [Registro de cambios](log.md) - Historial cronológico de cambios del bundle OKF/ODKN.

## Dominios de Datos

* [Vigilancia epidemiológica](datos/vigilancia/index.md) - 241 datasets provenientes de los formularios 302, 302a y 302b (casos, defunciones, estado nutricional, factores de riesgo, desarrollo infantil y emergencias).
* [Producción de servicios](datos/servicios/index.md) - 360 datasets provenientes de los formularios 301, 301a y 301b (consultas, vacunas, salud materna, internación, cirugía y otras prestaciones).

## Clasificaciones y Variables

* [Índice de referencias](referencias/index.md) - Tablas de referencia y clasificaciones territoriales del repositorio.
* [Municipios](referencias/municipios/readme.md) - Clasificación controlada de los 344 municipios del SNIS con códigos de departamento, provincia y municipio.
* [Variables canónicas](variables/index.md) - Definiciones semánticas Contract-First de las columnas transversales enlazadas a sus contratos Frictionless Data Package.

## Reglas Metodológicas

* [Reglas metodológicas del SNIS](rules/index.md) - Reglas documentadas sobre separación de formularios 301/302, ceros y totales, bandas de edad longitudinales, registros implausibles y correcciones de rótulos.

## Contexto, Descarga y Construcción

* [Contexto documental y SOAPS](contexto/index.md) - Formularios oficiales, instructivos de llenado transcritos y reglas extraídas del software SOAPS.
* [Descarga de tableros](descarga/index.md) - Copia fiel de los tableros del SNIS (2001-2025), dimensiones de establecimientos y extractor.
* [Construcción de datasets](construccion/index.md) - Pipeline reproducible en Python/DuckDB que transforma los tableros descargados en datasets Parquet y documentación ODKN/OKF.
