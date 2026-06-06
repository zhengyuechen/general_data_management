# CLAUDE.md — Data-Management Catalog (general)

A rebuildable **SQLite projection catalog** over raw measurement files from any data source. **Disk owns the bytes; the DB (`catalog.sqlite`) owns queryable metadata + parameters + lineage.** This is the source-agnostic version: a generic **kernel** plus a thin **adapter** per data source. Durable narrative goes in dated `*_summary.md` / `*_report.md` files under `output/`.

## Goal (where this is heading)

A central data-management system: one SQL database of all measurement metadata + lineage + parameters that **runs routine analysis automatically** (raw file → standard products), with raw bytes always on disk. A deterministic engine makes the routine products; an optional **LLM layer** sits on top later for natural-language query and novel analysis. The schema is **source-agnostic**: adding a new instrument/source is a new adapter + `INSERT`s, never a kernel rewrite.

Roadmap: **Phase 0** SQLite on a laptop → **Phase 1** Postgres + a file-watcher daemon (same schema, engine swap) → **Phase 2** LLM layer → on-acquisition analysis.

## Architecture — kernel + adapters

- **Kernel** (`catalog/`, source-agnostic, rarely changes): the schema spine, the ingest loop, dispatch + analyzer registry, lineage, sessions, and the CLIs.
- **Adapter** (`adapters/<source>/`, one per data source): implements a fixed contract so the kernel can catalog that source. **This is what you (Claude) write to add a source.** Full spec: `adapters/ADAPTER_CONTRACT.md`.

### The five domain-free tables

**subject** (the thing measured) · **source** (the instrument/generator) · **measurement** (one row per raw file) · **product** (any computed artifact) · **lineage** (product ↔ measurements, both directions). Only a few measurement attributes are source-specific; they live in a JSON `attributes` blob (hot keys promoted to columns).

## Operating rules (read before changing anything)

- **Projection principle.** Disk is truth; the DB is a *rebuildable* index. `rm catalog.sqlite && build` regenerates it. Operational data that a human asserts (parameters, calibration) lives in the DB as the source of truth — that's fine *because the DB is git-ignored and rebuilt from disk*; just document that deleting it means re-entering that data via the CLI.
- **Never `Read` a raw data file into your context.** Raw measurement files can be very large. Drive everything through the scripts, which read bytes via the adapter and return only small summaries/figures. Reading a raw file is only ever justified to debug a parser, and then just the header (`Read` with a tiny `limit`), never the data block.
- **No data constants in code.** Parameters / calibration live in the DB (a session/parameter row), edited via a CLI — never hardcoded in any Python file.
- **Plotting is always generic.** Drive the dispatch CLI with flags; never write a per-case plotting script.
- **Open/closed analysis.** A new analysis kind = one analyzer function + one registry line; reuse = flags.

## Adding things (the common Claude tasks)

- **Add a data source** → create `adapters/<source>/` implementing the contract (`matches`, `parse_name`, `read`, `check_integrity`, `extra_fields`, `analyzers`, optional `enrich`) + a synthetic-fixture test. No kernel change.
- **Add an analysis** → one analyzer function + one registry entry; reuse via flags.
- Each addition is a **bounded, test-driven task**: write a synthetic fixture, write the failing test, implement, make it pass.

## Conventions

- Figures → `figures/`; generated narrative markdown → `output/` (weekly recaps → `weekly_summary/`).
- Every result artifact under `results/<YYYY-MM-DD>_<HHMMSS>_<short-desc>/` — one folder per run, never loose files.
- Every markdown doc leads with a short `## Essentials` section, then `---`, then the complete detail.
- Tests use synthetic fixtures — no real data required to run the suite.

## Status

Scaffold only (docs + empty skeleton). The kernel and the first adapter are still to be built. See `adapters/ADAPTER_CONTRACT.md` and the `catalog/` / `scripts/` / `tests/` placeholders.
