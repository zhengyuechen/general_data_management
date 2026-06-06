# Adapter contract

## Essentials

- One module (or package) per data source lives under `adapters/<source>/`.
- It implements a **fixed set of hooks** so the kernel can catalog that source. The kernel handles everything else (DB, ingest loop, dispatch, lineage, sessions, CLIs).
- **Adding a source = implement these hooks + a synthetic-fixture test. No kernel change.**

---

## Hooks

| Hook | Signature | Responsibility |
|---|---|---|
| `matches(path)` | `(Path) -> bool` | does this adapter own this file? (usually a glob / extension test) — lets one catalog hold many sources |
| `parse_name(filename)` | `(str) -> dict \| None` | the filename / ID grammar → structured fields; `None` if unparseable |
| `read(path)` | `(Path) -> (header: dict, data)` | read the raw file (wrap the source's own library, if any) |
| `check_integrity(data)` | `(data) -> (ok: bool, reason: str)` | quality / corruption / partial-usability gate at ingest |
| `extra_fields(header, data)` | `(dict, data) -> dict` | the source-specific measurement attributes (stored in the JSON `attributes` blob / extension columns) |
| `analyzers` | `dict[str, callable]` | the source's analysis kinds, registered with the kernel's dispatcher |
| `enrich(measurement, sidecars)` *(optional)* | `-> dict` | parse any sidecar / log files for extra fields |

## Rules

- **`read()` is never called by the model.** The kernel calls it during ingest/dispatch and surfaces only small results. Do not load raw bytes into the assistant's context.
- **No parameter constants in an adapter.** Calibration / settings come from the session/parameter row in the database, resolved by acquisition context.
- **Integrity is a concept, not a fixed check.** Each source defines what "usable" means; a partially-corrupt file can still expose a usable prefix.
- **Analyzers follow open/closed.** Each is a function returning a small result + an artifact path; the kernel writes the lineage atomically.
- **Ship synthetic fixtures.** Each adapter includes tests that synthesize tiny valid/invalid files, so the suite runs with no real data.

## Minimal skeleton

```python
# adapters/example/__init__.py
from pathlib import Path

def matches(path: Path) -> bool:
    return path.suffix == ".dat"

def parse_name(filename: str) -> dict | None:
    ...                         # -> {"id": ..., "key_fields": ...} or None

def read(path: Path):
    ...                         # -> (header_dict, data)

def check_integrity(data):
    return True, "ok"           # -> (ok, reason)

def extra_fields(header, data) -> dict:
    return {}                   # -> source-specific measurement attributes

analyzers = {
    # "psd": psd_analyzer,      # name -> analyzer callable
}
```
