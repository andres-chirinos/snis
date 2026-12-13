---
type: Rule
title: "Bandas de edad semiabiertas y comparabilidad longitudinal"
description: "Regla metodológica sobre la codificación de edades como intervalo semiabierto [edad_desde, edad_hasta) y el reagrupamiento requerido entre gestiones."
status: stable
tags:
  - snis
  - regla
  - edad
  - longitudinal
  - metodologia
  - "TLP:CLEAR"
sources:
  - id: catalogo-datos
    resource: "/datos/README.md"
    title: "Catálogo y convenciones de lectura de los datos del SNIS"
  - id: poblacion-modulo
    resource: "/construccion/poblacion.py"
    title: "Módulo de traducción de etiquetas de población del SNIS"
generated:
  by: "antigravity/odkn-v0.4"
  at: "2026-12-13T01:25:00Z"
---

# Bandas de edad semiabiertas y comparabilidad longitudinal

Las columnas de edad en los datasets del SNIS representan la desagregación etaria declarada por el tablero de origen mediante tres columnas coordinadas: `edad_desde`, `edad_hasta` y `edad_grupo`.[^catalogo-datos]

## Convención de intervalo semiabierto `[edad_desde, edad_hasta)`

- Toda banda de edad se expresa en años como el intervalo semiabierto `[edad_desde, edad_hasta)`, donde el límite inferior está incluido y el límite superior está excluido.[^catalogo-datos][^poblacion-modulo]
- Las edades en meses y días se expresan en fracciones de año (`6 meses = 0,5`, días convertidos con `1 / 365,25`).[^catalogo-datos][^poblacion-modulo]
- Una banda expresada en el formulario como "1 a 4 años" incluye a quienes tienen 4 años cumplidos, por lo que se codifica como `edad_desde = 1` y `edad_hasta = 5`.[^catalogo-datos][^poblacion-modulo]
- Un valor nulo en `edad_hasta` indica una banda abierta sin límite superior (por ejemplo, `60+` con `edad_desde = 60` y `edad_hasta = NULL`).[^catalogo-datos]

## Cambios longitudinales entre gestiones

- Las bandas de edad publicadas por los formularios del SNIS cambian entre gestiones (por ejemplo, divisiones más finas en menores de 1 año o cambios en cortes de adultos y mayores).[^catalogo-datos]
- Antes de comparar conteos por edad entre distintas gestiones o formularios, se deben verificar las bandas disponibles en el `readme.md` del dataset y reagrupar los registros en intervalos compatibles utilizando `edad_desde` y `edad_hasta`.[^catalogo-datos]
- En ciertos formularios (`302` grupos 11 y 14 en 2008–2014, y `302b` grupos 06 y 07), las reglas de SOAPS contabilizan la columna rotulada "Menor de 1 año" desde los 2 hasta los 11 meses.[^catalogo-datos]

[^catalogo-datos]: Secciones «Población» y «Correcciones de rótulos» en [datos/README.md](../datos/README.md).
[^poblacion-modulo]: Implementación de la convención `[edad_desde, edad_hasta)` en [construccion/poblacion.py](../construccion/poblacion.py).
