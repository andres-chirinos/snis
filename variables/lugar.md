---
type: Variable
title: "Lugar de la atención o evento (`lugar`)"
description: "Definición semántica Contract-First del ámbito donde ocurrió la atención o el evento (dentro o fuera del establecimiento; servicio o domicilio) en los datasets del SNIS."
resource: "/datos/servicios/vacunas/bcg/datapackage.json#datos/lugar"
status: stable
tags:
  - snis
  - variable
  - poblacion
  - servicios
  - "TLP:CLEAR"
sources:
  - id: contrato-bcg
    resource: "/datos/servicios/vacunas/bcg/datapackage.json"
    title: "Data Package de Vacuna BCG"
  - id: catalogo-datos
    resource: "/datos/README.md"
    title: "Catálogo y convenciones de lectura de los datos del SNIS"
generated:
  by: "antigravity/odkn-v0.4"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  relations:
    - predicate: skos:related
      path: /rules/correcciones_rotulos.md
---

# Lugar de la atención o evento (`lugar`)

Indica si la atención, vacunación, parto o evento notificado ocurrió dentro del establecimiento de salud o fuera de él.[^catalogo-datos]

## Semántica y pares de categorías

- El tipo físico y la lista exacta de categorías presentes en cada dataset residen en su contrato `datapackage.json`, como el de [Vacuna BCG](../datos/servicios/vacunas/bcg/readme.md).[^contrato-bcg]
- Según el tipo de prestación y formulario, los datasets emplean uno de dos pares de valores:
  - `dentro` / `fuera`: indica si la actividad ocurrió dentro o fuera del establecimiento (frecuente en vacunas, control de enfermedades y eventos de vigilancia).[^catalogo-datos][^contrato-bcg]
  - `servicio` / `domicilio`: distingue atenciones o nacimientos ocurridos en servicio de salud frente a domicilio (frecuente en salud materna y neonatal, como [Partos](../datos/servicios/salud_materna_neonatal/partos/readme.md)).[^catalogo-datos]

## Advertencias sobre rótulos de origen

- En ciertos formularios (como las vacunas `301a` de 2015–2023 o el grupo `10` del `302a` de 2024–2025), las plantillas del tablero rotulan columnas de `lugar` con etiquetas de sexo o duplican `DENTRO`/`FUERA`; las correcciones aplicadas con respaldo de SOAPS se documentan en [Correcciones basadas en evidencia para rótulos de plantillas SNIS](../rules/correcciones_rotulos.md).[^catalogo-datos]

[^contrato-bcg]: Contrato Frictionless Data Package de referencia en [datos/servicios/vacunas/bcg/datapackage.json](../datos/servicios/vacunas/bcg/datapackage.json).
[^catalogo-datos]: Secciones «Población» y «Correcciones de rótulos» en [datos/README.md](../datos/README.md).
