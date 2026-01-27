# Tutorial: Sample Analysis

Goal: process **one** LC–MS(/MS) file into a high-quality feature table, link MS2 scans, and export results.

Prerequisites:
- Read [Core Concepts](Concepts) once (especially `_id` vs `_uid`).

## 1) Load a file

```python
import masster

sample = masster.Sample(filename="data.mzML")
sample.info()
```

Notes:
- Vendor formats (`.wiff/.raw/.d`) are supported when `rawreader` is installed.
- Use `.sample5` for fast reload of an already-processed sample.

## 2) Detect MS1 features

Feature detection is usually controlled by a few key parameters:
- `noise` (instrument-dependent)
- `chrom_peak_snr` (how strict the peak acceptance is)
- `chrom_fwhm` (roughly half the chromatographic peak width)

```python
sample.find_features(noise=200, chrom_fwhm=0.5, chrom_peak_snr=10)
```

Inspect the results:

```python
sample.features_df
```

## 3) (Optional) Adduct detection

```python
sample.find_adducts()
```

## 4) Link MS2 scans to features

```python
sample.find_ms2()
```

This populates MS2-related columns in `features_df` (e.g. linked scan IDs / cached spectra).

## 5) Save + export

```python
sample.save()               # writes .sample5
sample.export_csv()         # feature table
sample.export_excel()       # feature table in Excel
sample.export_mgf()         # MS2 spectra for searching
sample.export_history()     # processing audit trail
sample.export_acquisition() # LC/MS metadata (when available)
```

Batch MGF export (multiple filter settings) is available via `export_mgf_batch()` and may require [massterissimo](Optional-Massterissimo).

## 6) Quick plots

```python
sample.plot_2d()
sample.plot_feature_stats()
sample.plot_tic()
sample.plot_bpc()
```

Next:
- For MS2 export details (DDA vs DIA), see [Tutorial: MS2 + MGF Export](Tutorial-MS2-and-MGF).
- For multi-sample analysis, go to [Tutorial: Study Analysis](Tutorial-Study-Analysis).

