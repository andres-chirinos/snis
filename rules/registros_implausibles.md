---
type: Rule
title: "Publicación transparente de registros implausibles"
description: "Regla metodológica que conserva intactos los registros demográficamente implausibles del SNIS y los documenta con su volumen en tablas de advertencia."
status: stable
tags:
  - snis
  - regla
  - calidad-datos
  - implausibles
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

# Publicación transparente de registros implausibles

Algunas filas provenientes de los tableros del SNIS presentan combinaciones de población excluidas por la definición biológica o clínica de la variable (por ejemplo, cáncer de próstata registrado en mujeres, trastornos del puerperio registrados en hombres o diabetes gestacional en mujeres de 60 años y más).[^catalogo-datos]

## Política de no eliminación

- **Conservación fiel:** estos registros se publican exactamente tal como fueron notificados en el tablero de origen, sin descartarlos ni reimputarlos automáticamente, porque no existe información auxiliar suficiente para determinar si el error ocurrió en la variable, en el sexo o en la banda de edad.[^catalogo-datos]
- **Criterios declarados en código:** las poblaciones biológicamente esperadas se declaran explícitamente en las reglas de [`construccion/conceptos.py`](../construccion/README.md) para detectar y cuantificar filas fuera de población durante el procesamiento.[^construccion-pipeline]
- **Transparencia en cada dataset:** cada `readme.md` afectado incluye una sección de advertencias y una tabla de registros implausibles con su volumen exacto, delegando en la persona que analiza la decisión documentada de conservarlos o filtrarlos.[^catalogo-datos]

[^catalogo-datos]: Sección «Registros implausibles» en [datos/README.md](../datos/README.md).
[^construccion-pipeline]: Reglas de población posible en [construccion/README.md](../construccion/README.md).
