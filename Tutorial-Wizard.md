# Tutorial: Wizard Pipeline (Recommended)

Goal: generate reproducible scripts once, iterate quickly, then run a full analysis end‑to‑end.

The `Wizard` workflow is the best default for real studies because it:
- encodes your processing choices in scripts you can version-control, and
- produces a consistent output layout (`study.xlsx`, `consensus.csv`, `consensus.mgf`, etc.).

## 1) Create scripts (once)

```python
import masster

w = masster.Wizard(
    input_glob="data/*.sample5",
    output_folder="results",
)
w.create_scripts()
```

This generates (names may vary depending on your setup):
- `1_processing.py` — the processing recipe (feature detection → alignment → merge → export)
- `2_notebook.py` — an interactive analysis notebook/recipe

## 2) Iteratively test + refine

Edit `1_processing.py` (parameters, filtering, alignment settings), then run it on a small subset until you’re happy.

## 3) Run the full analysis

Run `1_processing.py` on the full dataset.

## 4) Inspect outputs

The primary artifact is typically:
- `study.xlsx`

For interpretation and downstream analysis, see:
- [Tutorial: Interpret Results](Tutorial-Interpret-Results)

