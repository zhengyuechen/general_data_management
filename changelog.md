# Changelog

All notable changes to this project. Newest first. Dates are `YYYY-MM-DD`.

## Essentials

- A source-agnostic, rebuildable **SQLite projection catalog** over raw measurement files: disk owns the bytes, the DB owns queryable metadata + parameters + lineage.
- A generic **kernel** plus a thin **adapter** per data source. Currently a scaffold — docs + an empty skeleton.

---

## 2026-06-06

### Added
- Initial **scaffold**: generic `README.md` and `CLAUDE.md`, this `changelog.md`, a `.gitignore`, an empty folder skeleton (`catalog/`, `scripts/`, `tests/`, `adapters/`), and the per-source interface spec `adapters/ADAPTER_CONTRACT.md`.
- Architecture and conventions forked from a working instrument-specific instance and stripped to the source-agnostic kernel + adapter design. The kernel and the first adapter are still to be built.
