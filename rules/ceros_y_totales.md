---
type: Rule
title: "Política de ceros y ausencia de filas de total"
description: "Regla metodológica que explica por qué los datasets del SNIS publican únicamente eventos positivos sin filas de cero ni filas de total."
status: stable
tags:
  - snis
  - regla
  - ceros
  - totales
  - metodologia
  - "TLP:CLEAR"
sources:
  - id: catalogo-datos
    resource: "/datos/README.md"
    title: "Catálogo y convenciones de lectura de los datos del SNIS"
  - id: construccion-pipeline
    resource: "/construccion/README.md"
    title: "Pipeline de construcción de datasets del SNIS"
generated:
  by: "antigravity/odkn-v0.4"
  at: "2026-12-13T01:25:00Z"
---

# Política de ceros y ausencia de filas de total

El SNIS registra eventos notificados y no ausencias: el sistema de origen no distingue entre "cero casos" y "establecimiento o municipio que no notificó".[^catalogo-datos]

## Ausencia de filas con valor cero

- Los datasets publicados en [`datos/`](../datos/README.md) contienen únicamente filas con valores positivos (`valor > 0`), filtradas en el paso 4 del pipeline de construcción.[^construccion-pipeline]
- Una combinación ausente de municipio, periodo y población indica que no hubo registros positivos para esa combinación, no necesariamente una incidencia observada igual a cero.[^catalogo-datos]
- Para análisis que requieren completar ceros explícitos (promedios, tasas o modelos de conteo), debe generarse el producto cartesiano de los municipios de referencia ([`referencias/municipios/datos.parquet`](../referencias/municipios/readme.md)) por los periodos de interés y unirlo con `LEFT JOIN` aplicando `COALESCE(valor, 0)`.[^catalogo-datos]

## Ausencia de filas de total

- Ningún dataset incluye filas precalculadas de totales marginales o generales; para obtener totales por municipio, gestión o categoría, se deben sumar las filas del detalle.[^catalogo-datos]
- En el paso 2 del pipeline, cuando una variable del tablero contiene tanto columnas de detalle como columnas de total, se publica únicamente el detalle y se descarta la columna de total; solo si una variable carece de detalle con valores se publica el total sin desagregación.[^construccion-pipeline]

[^catalogo-datos]: Sección «Ceros y totales» en [datos/README.md](../datos/README.md).
[^construccion-pipeline]: Descripción de los pasos 2 y 4 en [construccion/README.md](../construccion/README.md).
