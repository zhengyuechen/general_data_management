# `scripts/` — run-from-root CLIs (to be built)

Generic, source-agnostic entry points. Run them from the repo root.

Planned:
- **build_catalog.py** — build/refresh `catalog.sqlite` over the data roots (idempotent + incremental).
- **catplot.py** — the generic plot/dispatch CLI. Selection by flags (`--where`, etc.); a new *kind* of plot is one analyzer, reusing a kind is just different flags. Never write a per-case plotting script.
- **sessionlog.py** — record/read a session's parameters (calibration/settings) + human notes; the parameters are the source of truth, edited here, never hardcoded.
