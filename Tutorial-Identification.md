# Tutorial: Identification

This tutorial describes identification workflows around MASSter outputs.

Two common patterns:

1. **MS1 library matching inside MASSter** (fast, broad, lower confidence).
2. **MS2 identification in external tools** (higher confidence, tool-specific).

## A) MS1 identification inside MASSter (`lib_load` + `identify`)

Typical flow in a `Study`:

```python
# Load a built-in library (examples: "hsapiens", "scerevisiae", "ecoli")
study.lib_load("hsapiens")

# Identify consensus features via MS1 matching
study.identify()
```

Results are written to identification tables and also summarized into “top ID” columns where applicable.

## B) MS1+MS2 identification (`identify2`)

An integrated MS1+MS2 identification workflow is available as `identify2()` and may require [massterissimo](Optional-Massterissimo).

## C) External MS2 tools (TIMA / LipidOracle)

MASSter’s role here is to export the right files:
- `consensus.csv` (feature table for metadata and filtering)
- `consensus.mgf` (spectra for database search / annotation)

After running the external tool, you typically:
- copy the tool output into your project,
- import results back into MASSter,
- filter/refine annotations,
- update exported tables/plots.

### C1) TIMA (general metabolomics MS/MS)

1. Export MGF + consensus table (Wizard pipelines usually do this already).
2. Run TIMA outside MASSter.
3. Import results:

```python
study.import_tima("path/to/tima_output")
```

### C2) LipidOracle (lipid MS/MS)

1. Export MGF.
2. Run LipidOracle outside MASSter.
3. Import results:

```python
study.import_oracle("path/to/oracle_output")
```

## D) Managing identifications inside MASSter

Common operations:

```python
# Full joined identification table (id_df + library columns)
id_df = study.get_id()

# Select and filter identifications (examples)
high_conf = study.id_select(score=(0.8, 1.0))
study.id_filter(high_conf)

# Recompute/refresh “top ID” summary columns in consensus/features tables
study.id_update()
```

To understand the exported artifacts, see:
- [Tutorial: Interpret Results](Tutorial-Interpret-Results)
