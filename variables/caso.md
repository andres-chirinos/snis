---
type: Variable
title: "Tipo de caso o atención (`caso`)"
description: "Definición semántica Contract-First de la condición de atención o caso (nuevo, repetido, seguimiento o primera) tal como la registran los formularios del SNIS."
resource: "/datos/servicios/consultas/consulta_externa/datapackage.json#datos/caso"
status: stable
tags:
  - snis
  - variable
  - poblacion
  - consultas
  - "TLP:CLEAR"
sources:
  - id: contrato-consulta-externa
    resource: "/datos/servicios/consultas/consulta_externa/datapackage.json"
    title: "Data Package de Consulta externa"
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

# Tipo de caso o atención (`caso`)

Distingue si la atención o notificación corresponde a un episodio nuevo, repetido, de seguimiento o primera atención, respetando la distinción registrada por cada formulario del SNIS.[^catalogo-datos]

## Semántica y valores de dominio

- El tipo físico y las categorías presentes en cada dataset viven exclusivamente en su contrato `datapackage.json`, como el de [Consulta externa](../datos/servicios/consultas/consulta_externa/readme.md).[^contrato-consulta-externa]
- A través de los datasets que incluyen esta dimensión, aparecen las categorías `nuevo`, `repetido`, `seguimiento` y `primera`, según la terminología del formulario correspondiente (por ejemplo, `nuevo` y `repetido` en consultas y en el formulario mensual `302b` de enfermedades no transmisibles).[^catalogo-datos]

## Advertencias de interpretación

- En algunos grupos de los tableros originales (como el `302b` en 2015 o los controles de crecimiento `301` de 2008–2009), las plantillas intercambian o repiten rótulos entre `caso` y `sexo`; las correcciones aplicadas y su evidencia están documentadas en [Correcciones basadas en evidencia para rótulos de plantillas SNIS](../rules/correcciones_rotulos.md).[^catalogo-datos]
- Para conocer el criterio operativo exacto de «caso nuevo» frente a «repetido» en cada periodo, deben consultarse los instructivos oficiales en [`contexto/`](../contexto/index.md).

[^contrato-consulta-externa]: Contrato Frictionless Data Package de referencia en [datos/servicios/consultas/consulta_externa/datapackage.json](../datos/servicios/consultas/consulta_externa/datapackage.json).
[^catalogo-datos]: Secciones «Población» y «Correcciones de rótulos» en [datos/README.md](../datos/README.md).
