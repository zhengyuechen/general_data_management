# `catalog/` — the kernel (to be built)

The source-agnostic core. No source-specific code lives here.

Planned modules:
- **schema** — the five domain-free tables (subject, source, measurement, product, lineage) + sessions/parameters; DB init + migrations.
- **ingest loop** — walk the data roots → for each file, dispatch to the matching adapter → parse / read / integrity-check / upsert one row (idempotent, incremental by size/mtime, path-keyed, content-hashed).
- **dispatch + registry** — select measurements by query/flags, run an analyzer, write the product + lineage atomically.
- **lineage** — product ↔ measurement, both directions.
- **sessions** — shared parameters/calibration a measurement inherits by acquisition context (resolution strategy is pluggable).

See `../adapters/ADAPTER_CONTRACT.md` for the boundary between the kernel and a source adapter.
