---
type: Reference
title: "Estadísticas del SNIS de Bolivia"
description: "Datos de salud de Bolivia de 2001 a 2025, por municipio y por semana o mes, provenientes del Sistema Nacional de Información en Salud (SNIS)."
status: stable
tags:
  - snis
  - bolivia
  - salud-publica
  - documentacion
  - "TLP:CLEAR"
generated:
  by: "antigravity/odkn-v0.4"
  at: "2026-12-13T01:25:00Z"
x-odkn:
  relations:
    - predicate: dct:spatial
      ref: wd:Q750
---

# Estadísticas del SNIS de Bolivia

Datos de salud de Bolivia de 2001 a 2025, por municipio y por semana o mes, preparados para investigación. Vienen
de los tableros del Sistema Nacional de Información en Salud (SNIS) del Ministerio de Salud y Deportes: casos y
muertes que notifica la vigilancia epidemiológica, y consultas, vacunas, partos y otras prestaciones de los
establecimientos de salud.

**Para usar los datos, empiece por el [catálogo](datos/README.md).** Lista todos los datasets con sus gestiones,
periodicidad y desagregación, y explica cómo leerlos. Cada dataset tiene su propio `readme.md`.

```sql
-- duckdb, desde esta carpeta: casos de tos ferina por gestión
select gestion, sum(casos) as casos
from 'datos/vigilancia/casos/tos_ferina/datos.parquet'
group by gestion order by gestion;
```

## Contenido

| Carpeta o archivo | Qué contiene |
| --- | --- |
| [`index.md`](index.md) | Índice maestro OKF v0.3 / ODKN v0.4 con navegación progresiva del bundle. |
| [`datos/`](datos/README.md) | Los datasets para análisis: datos en parquet, `readme.md` y `datapackage.json`. |
| [`referencias/`](referencias/municipios/readme.md) | Tablas de apoyo: códigos y nombres de municipios. |
| [`variables/`](variables/index.md) | Definiciones semánticas canónicas (`type: Variable`) enlazadas a los contratos Data Package. |
| [`rules/`](rules/index.md) | Reglas metodológicas (`type: Rule`) sobre formularios, ceros, bandas de edad, implausibles y correcciones de rótulos. |
| `.odkn/` | Sidecars ODKN de Capa 2 (`.odkn/access/` para DuckDB) y Capa 3 (`.odkn/policy/` con guardrails y oferta ODRL 2.2). |
| [`descarga/`](descarga/README.md) | Copia fiel de los tableros del SNIS y el programa que la descarga. |
| [`contexto/`](contexto/README.md) | Formularios, instructivos y reglas del software SOAPS que ayudan a interpretar los tableros. |
| [`construccion/`](construccion/README.md) | Código que convierte la descarga en los datasets y su documentación. |

## Formato ODKN / OKF v0.3

Este repositorio está estructurado como un bundle conforme a **Open Knowledge Format (OKF v0.3)** y **Open Data
Knowledge Network (ODKN v0.4)** con techo de visibilidad `TLP:CLEAR`:

- **Capa 1 (Semántica y contratos):** el índice raíz [`index.md`](index.md), los conceptos `Dataset`,
  `Classification`, `Variable`, `Rule`, `Pipeline` y `Reference` en Markdown con frontmatter YAML y bloque `x-odkn`,
  y los contratos Frictionless Data Package (`datapackage.json`) con hashes SHA-256 verificables.
- **Capa 2 (Acceso):** descriptores tabulares en `.odkn/access/` que declaran la lectura local mediante `duckdb-tabular`.
- **Capa 3 (Gobernanza):** hints no autoritativos (`authoritative: false`, nivel `L0`) y política compartida ODRL 2.2 en `.odkn/policy/`.

Para validar, verificar o exponer el catálogo localmente vía MCP con el CLI de `odkn`:

```bash
odkn validate . --strict --check-crosswalk --json
odkn verify . --all --json
odkn mcp serve --bundle .
```

## Cómo reproducir

1. `descarga/`: descargar los tableros ([instrucciones](descarga/README.md)).
2. `contexto/sistemas/soaps/`: extraer las reglas de SOAPS ([instrucciones](contexto/sistemas/soaps/README.md)).
3. `construccion/`: construir y documentar los datasets ([instrucciones](construccion/README.md)).
