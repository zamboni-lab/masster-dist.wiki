# Tutorial: ZTScan / DIA Data

Goal: process DIA-like data (including ZTScan), use quality metrics, and export spectra suitable for identification.

ZTScan/DIA workflows rely heavily on two fragment-quality metrics:
- `q1_ratio`: isolation specificity (higher is better)
- `eic_corr`: co-elution of fragment with precursor (higher is better)

## 1) Load + detect features

```python
import masster

sample = masster.Sample("ztscan_data.mzML")
sample.find_features()
```

## 2) Link MS2 scans (enable DIA statistics)

```python
sample.find_ms2(dia_stats=True)
```

## 3) Export MGF with DIA filters

The two metrics you’ll tune most often:
- `q1_ratio_min` (isolation specificity)
- `eic_corr_min` (co-elution proxy)

```python
sample.export_mgf(
    "ztscan_filtered.mgf",
    use_cache=False,
    dia_stats=True,
    q1_ratio_min=0.3,   # moderate default
    eic_corr_min=0.5,   # moderate default
    clean=True,
)
```

Rule of thumb thresholds (adjust per dataset):
- `q1_ratio_min`: 0.3 (permissive) → 0.5 (clean) → 0.7 (very strict)
- `eic_corr_min`: 0.5 (permissive) → 0.7 (high confidence)

## 4) Visual QC

Common QC plots:
- feature map with MS2 overlay,
- spectrum plots colored by `q1_ratio` or `eic_corr`,
- fragment EICs (precursor + top fragments).

Examples:

```python
sample.plot_ms2_eic(feature_id=1134, n=20)
sample.plot_ms2_q1(feature_id=1134)
```

If you want to sweep thresholds systematically, `export_mgf_batch()` is available via [massterissimo](Optional-Massterissimo).
