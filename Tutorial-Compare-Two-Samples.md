# Tutorial: Compare Two Samples

Goal: compare features between two samples to find common vs unique signals and visualize differences.

## 1) Process both samples consistently

```python
from masster import Sample

s1 = Sample("sample1.mzML")
s2 = Sample("sample2.mzML")

for s in (s1, s2):
    s.find_features(chrom_fwhm=0.5, chrom_peak_snr=10, noise=200)
```

## 2) Extract unique/common subsets

```python
# Features unique to s1
unique_s1 = s1.features_compare(s2, mz_tol=0.005, rt_tol=10, selection="sample")

# Features present in both
common = s1.features_compare(s2, selection="common")

# Features unique to s2 (relative to s1)
unique_s2 = s1.features_compare(s2, selection="reference")
```

## 3) Visualize distributions

```python
s1.plot_comparison(s2, mz_tol=0.005, rt_tol=10)
```

Tips:
- Use tighter tolerances for stricter matching.
- Ensure both samples were processed with comparable parameters for meaningful comparisons.

