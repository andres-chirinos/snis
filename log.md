# Registro de Cambios

## 2026-12-13

- Migración completa del repositorio de OKF v0.2 a OKF v0.3 y ODKN v0.4.
- Actualizado `index.md` raíz con `okf_version: "0.3"` y sobre `x-odkn` (`base_uri`, `tlp_ceiling: TLP:CLEAR`, `trust_policy: gradual`, `prefixes`, `type_map`) y añadido `.gitattributes` para forzar finales de línea LF.
- Migrados los 601 datasets en `datos/` (`type: Dataset`) y `referencias/municipios` (`type: Classification`) con frontmatter OKF v0.3 y bloque `x-odkn` (`metadata`, `contracts`, `distributions` con SHA-256 y tamaño en bytes, `coverage`, `lineage`, `relations` y citas `[^id]`).
- Incorporadas las capas ODKN v0.4 en `.odkn/access/` (descriptores tabulares `duckdb-tabular`) y `.odkn/policy/` (guardrails no autoritativos y oferta ODRL 2.2 compartida).
- Publicados los conceptos canónicos Contract-First en `variables/` (`type: Variable`) y las reglas metodológicas en `rules/` (`type: Rule`), junto con la jerarquía de índices sin frontmatter `index.md` en subdirectorios.
- Actualizados `construccion/p05_documentacion.py`, `llms.txt` y la documentación manual (`README.md`, `construccion/`, `contexto/`, `descarga/`) a OKF v0.3 + ODKN v0.4.

## 2026-11-14

- Agregado frontmatter YAML conforme a OKF v0.2 en todos los documentos Markdown estáticos y generados.
- Actualizado `construccion/p05_documentacion.py` para emitir frontmatter OKF (`type: dataset`, `contracts`, `skos`, `sources`) en cada `readme.md`, `referencias/municipios/readme.md` y `datos/README.md`.
- Generado `index.md` raíz (`type: dcat:Catalog`) y `llms.txt` para indexación y descubrimiento con `okf` y `datamesh`.
