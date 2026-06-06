# Data-Management Catalog

A rebuildable **SQLite projection catalog** over raw measurement files from any instrument or data source. The raw bytes stay on disk; the database holds the queryable **metadata, parameters, and lineage**. A generic **kernel** does the cataloging; a thin **adapter** per data source teaches it how to read that source.

## Essentials

- **Kernel + adapters.** The kernel (schema spine, ingest loop, dispatch, registry, lineage, sessions, CLIs) is source-agnostic and rarely changes. Each data source is a small adapter implementing a fixed contract.
- **Projection principle.** Disk owns the bytes; the DB is a *rebuildable index* — `rm catalog.sqlite && rebuild` regenerates it from disk.
- **One DB, many sources.** Each file is dispatched to the matching adapter by pattern, so one catalog holds every source — with unified queries and cross-source lineage.
- **Open/closed analysis.** A new analysis = one analyzer function + one registry line; reusing one = different CLI flags.

## Status

**Scaffold only** — docs + an empty skeleton. The kernel and the first adapter are still to be built (mostly by Claude). Start from `adapters/ADAPTER_CONTRACT.md` and `CLAUDE.md`.

## Requirements

- Python 3.10+ with a standard scientific stack (`numpy`, `pandas`, `matplotlib`).
- Per-source reader libraries as needed — each adapter declares its own.

## Quick start (target shape — not yet implemented)

```bash
python -m pytest tests/ -q                 # the test suite (synthetic fixtures, no real data)
python scripts/build_catalog.py            # crawl the data roots -> catalog.sqlite (idempotent, incremental)
python scripts/catplot.py <kind> --where "..."   # plot any selection through one generic CLI
python scripts/sessionlog.py ...           # record/read a session's parameters + notes
```

## Layout

```
catalog/    the source-agnostic KERNEL: schema spine, ingest loop, dispatch, registry, lineage, sessions
adapters/   one module per data SOURCE (parse/read/integrity/fields/analyzers) + ADAPTER_CONTRACT.md
scripts/    run-from-root CLIs: build, generic plot/dispatch, session log
tests/      pytest suite over synthetic fixtures
```

## How it works

### The kernel (generic)

Five domain-free tables: a **subject** (the thing measured), a **source** (the instrument/generator), a **measurement** (one row per raw file), a **product** (any computed artifact), and a **lineage** join (product ↔ measurements, both directions). The ingest loop walks the data roots and, for each file, dispatches to the matching adapter: **parse name → read → integrity-check → upsert one row** (idempotent, incremental by size/mtime, path-keyed, content-hashed).

### The adapter (per source)

A small module implementing a fixed contract — `matches`, `parse_name`, `read`, `check_integrity`, `extra_fields`, `analyzers`, and an optional `enrich`. This is the only code written per source; the kernel handles everything else. Full spec: `adapters/ADAPTER_CONTRACT.md`.

### Sessions & parameters

A measurement inherits shared parameters (settings, calibration) from the **session** it was acquired in, resolved by a pluggable strategy (by date range, by folder, or by an explicit key). Parameters live in the session row in the database — **never hardcoded in code**.

### Heterogeneous metadata

The generic spine columns are shared; per-source attributes differ. The default strategy is a JSON `attributes` blob for the long tail, promoting frequently-queried keys to indexed columns or a small per-source extension table.

## Conventions

- Figures → `figures/`; generated narrative markdown → `output/` (weekly recaps → `weekly_summary/`).
- Every result artifact goes under `results/<YYYY-MM-DD>_<HHMMSS>_<short-desc>/` — one folder per run.
- Every markdown doc leads with a short `## Essentials` section, then the full detail.
- Plotting is always driven through the generic dispatch CLI — no per-case plotting scripts.
