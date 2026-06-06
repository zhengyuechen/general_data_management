# `tests/` — pytest over synthetic fixtures (to be built)

The suite runs with **no real data**: kernel tests use synthetic fixtures, and each adapter ships its own fixtures that synthesize tiny valid/invalid files.

Run from this folder:

```bash
python -m pytest tests/ -q
```

When adding a source or an analysis, write the synthetic fixture and the failing test first, then implement until it passes.
