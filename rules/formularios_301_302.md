---
type: Rule
title: "Separación de formularios 301/301a/301b y 302/302a/302b"
description: "Regla metodológica que gobierna la continuidad entre formularios históricos del SNIS y prohíbe unir 301a con 301b dentro de un mismo dataset."
status: stable
tags:
  - snis
  - regla
  - formularios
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

# Separación de formularios 301/301a/301b y 302/302a/302b

Cada establecimiento informa al Sistema Nacional de Información en Salud (SNIS) mediante formularios semanales o mensuales cuya estructura cambió en la gestión 2015.[^catalogo-datos]

## Producción de servicios (301, 301a y 301b)

- **2001–2014 (`301`):** un único formulario mensual registra todos los servicios.[^catalogo-datos]
- **2015–2025 (`301a` y `301b`):** el registro se divide en dos formularios mensuales complementarios: el `301a` para servicios de primer nivel y el `301b` para servicios de segundo y tercer nivel. El nivel corresponde al servicio y no al establecimiento, por lo que un hospital informa en ambos formularios.[^catalogo-datos]
- **Regla de separación:** ningún dataset une registros del `301a` con el `301b` porque son registros complementarios y no partes garantizadas de un mismo total.[^construccion-pipeline] Cuando una variable comparte el mismo nombre en ambos formularios, el dataset proveniente del `301b` lleva el sufijo `_301b` en la carpeta y `(formulario 301b)` en el título.[^catalogo-datos][^construccion-pipeline]
- **Continuidad desde `301`:** una variable del `301` (2001–2014) continúa en el dataset del `301a` con el mismo nombre o, si solo existe en `301b`, en el dataset del `301b`.[^catalogo-datos]

## Vigilancia epidemiológica (302, 302a y 302b)

- **2001–2014 (`302`):** formulario semanal de vigilancia epidemiológica.[^catalogo-datos]
- **2015–2025 (`302a` y `302b`):** el `302a` mantiene periodicidad semanal (`semana`) y el `302b` registra enfermedades no transmisibles y factores de riesgo con periodicidad mensual (`mes`).[^catalogo-datos]
- Si un dataset combina formularios semanales y mensuales, incluye ambas columnas (`semana` y `mes`) y cada fila informa únicamente una de ellas.[^catalogo-datos]

## División por cambios de categorías o definición

Un dataset mantiene un único conjunto de categorías y una sola definición en todas sus gestiones.[^construccion-pipeline] Cuando el formulario altera las categorías o el alcance de una variable, la serie se divide en datasets por periodo con las gestiones en el nombre y se enlaza en la sección de datasets relacionados, en lugar de asumir equivalencia entre periodos.[^catalogo-datos][^construccion-pipeline]

[^catalogo-datos]: Convenciones de formularios y categorías en [datos/README.md](../datos/README.md).
[^construccion-pipeline]: Reglas del paso 3 (series) en [construccion/README.md](../construccion/README.md).
