---
type: log
title: "Registro de cambios OKF - SNIS Bolivia"
description: "Libro de contabilidad cronológico (ledger) de cambios y conformidad OKF v0.2 del repositorio SNIS."
generated:
  by: "process:construccion/p05_documentacion.py"
---

# Registro de Cambios (OKF Ledger)

## 2026-11-14 — Adaptación a Open Knowledge Format (OKF v0.2)

- Agregado frontmatter YAML conforme a OKF v0.2 en todos los documentos Markdown estáticos y generados.
- Actualizado `construccion/p05_documentacion.py` para emitir frontmatter OKF (`type: dataset`, `contracts`, `skos`, `sources`) en cada `readme.md`, `referencias/municipios/readme.md` y `datos/README.md`.
- Generado `index.md` raíz (`type: dcat:Catalog`) y `llms.txt` para indexación y descubrimiento con `okf` y `datamesh`.
