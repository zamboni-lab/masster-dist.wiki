# Tutorial: MS2 + MGF Export

Goal: produce high-quality MGF files for MS2 identification tools, and understand the processing pipeline.

Prerequisites:
- You’ve run `find_features()` and linked MS2 scans (`find_ms2()`), either in a `Sample` or in a `Study` workflow.

## 1) Minimal workflow (Sample)

```python
import masster

sample = masster.Sample("data.mzML")
sample.find_features()
sample.find_ms2()
sample.export_mgf("sample.mgf")
```

## 2) Selection strategies (what you export)

Most of the time you want one representative spectrum per feature:

```python
sample.export_mgf("best.mgf", selection="best")
```

Other useful modes:

- `selection="all"`: export all MS2 scans for each feature (bigger file; good for manual review)
- `selection="all", merge=True`: merge scans into a consensus spectrum (can improve S/N)

## 3) How spectrum processing works (high-level)

When exporting or retrieving spectra, MASSter can apply a sequence of operations such as:
- centroiding (if profile data),
- deisotoping,
- precursor window trimming,
- baseline/noise cleaning,
- DIA-specific metrics (if enabled).

Key idea: **export settings control which peaks survive**, and those choices change identification performance.

## 4) Export parameters you’ll tune most often

Common “big levers”:
- `clean=True/False`: baseline cleaning (often good for database searching)
- `deisotope=True/False`: remove isotope peaks (often good for searching)
- `inty_min`: absolute minimum peak intensity
- `precursor_trim`: remove ±window around precursor (MS2 only)

## 4) DIA / ZTScan: quality metrics

For DIA-like acquisitions, MASSter can compute:
- `q1_ratio`: isolation specificity
- `eic_corr`: chromatographic co-elution proxy for fragments

Important: for DIA metrics you typically need:

```python
sample.export_mgf(
    "dia.mgf",
    use_cache=False,
    dia_stats=True,
    q1_ratio_min=0.7,
    eic_corr_min=0.8,
    clean=True,
)
```

Tutorial: [ZTScan / DIA](Tutorial-ZTScan)

## 5) Batch export across parameter grids

If you want to sweep filter thresholds (e.g. for method development), use `export_mgf_batch()` which is provided via [massterissimo](Optional-Massterissimo).
