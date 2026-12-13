---
type: Rule
title: "Correcciones basadas en evidencia para rótulos de plantillas SNIS"
description: "Regla metodológica que documenta cuándo y con qué evidencia empírica, normativa o de SOAPS se corrigen encabezados mal rotulados en los tableros del SNIS."
status: stable
tags:
  - snis
  - regla
  - correcciones
  - etiquetas
  - soaps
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

# Correcciones basadas en evidencia para rótulos de plantillas SNIS

Cada columna de los tableros web del SNIS tiene un encabezado de hasta tres niveles separados por ` | ` construido mediante plantillas compartidas.[^catalogo-datos] En ciertos grupos de variables y gestiones, la plantilla del tablero no describe correctamente el contenido real de las columnas (por ejemplo, rotula `NUEVO`/`REPETIDO` o `DENTRO`/`FUERA` sobre columnas que en realidad codifican sexo, lugar o servicio).[^catalogo-datos]

## Principio de corrección verificable

- Ningún encabezado se corrige sin respaldo explícito en al menos una de tres fuentes: las reglas internas extraídas del software SOAPS, los formularios e instructivos oficiales publicados por el Ministerio de Salud o la consistencia cuantitativa con totales y series adyacentes.[^catalogo-datos]
- Todas las correcciones viven centralizadas en `CORRECCIONES` dentro de [`construccion/poblacion.py`](../construccion/README.md) junto con su evidencia; el paso 5 copia automáticamente la explicación correspondiente en el `readme.md` de cada dataset afectado y en el catálogo general.[^construccion-pipeline]

## Casos principales cubiertos

Entre los patrones corregidos con evidencia documentada en el catálogo se encuentran:[^catalogo-datos]

- **Reetiquetado de sexo, lugar o caso por plantilla errónea:** vacunas `301a` (2015–2023) donde el segundo nivel `DENTRO`/`FUERA` corresponde a hombre/mujer según SOAPS 6.0.1; grupos `01`, `05`, `06`, `07` y `10` del `302b` donde `NUEVO`/`REPETIDO` corresponde a hombre/mujer; grupo `10` del `302a` (2024–2025) donde `MASCULINO`/`FEMENINO` corresponde a dentro/fuera según SOAPS 7.0.1; y tratamientos de chagas/leishmaniasis en `301`/`301a` donde columnas repetidas de sexo corresponden a tratamiento iniciado y concluido.[^catalogo-datos]
- **Columnas sin rótulo o con desplazamiento de encabezados:** actividades de enfermería `301b` (2024–2025) mapeadas a emergencias, consulta externa e internación según el formulario e instructivo 2024; bandas de edad sin rótulo en anticoncepción (`301a` 2015–2016) e interrupción legal del embarazo (2021–2022); y el desplazamiento de encabezados del grupo `09` del `302a` (2021–2025) por repetición de `f. 15 - 19 años - F`.[^catalogo-datos]
- **Totales rotulados como sexo único:** variables del `302` (2001–2007) donde `-M` vale siempre 0 y `TOTAL-H` coincide con `TOTAL`, o grupo `13` (2001–2003) con una sola columna `TOTAL-M`, que se publican sin desagregación de sexo.[^catalogo-datos]

[^catalogo-datos]: Sección «Correcciones de rótulos» en [datos/README.md](../datos/README.md).
[^construccion-pipeline]: Descripción de `poblacion.py` y `CORRECCIONES` en [construccion/README.md](../construccion/README.md).
