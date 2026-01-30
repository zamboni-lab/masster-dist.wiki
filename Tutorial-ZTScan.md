# Tutorial: Processing ZTScan data


## Preamble 

ZTScan is a fascinating DIA aquisition mode implemented on the SCIEX 8600 and the 7600+ ZenoTOF systems. 

Classical DIA/SWATH approaches use a set of overlapping Q1 isolation windows of 10-50 Da (depending on the vendor, instrument, speed, ...) to fragment virtually every MS1 feature in chunks. Compared to DDA that uses Q1 solation windows of ca. 1-2 Da, DIA fragments larger packets of precursors simultaneously, and measures the combined MS2 spectrum that includes all fragments of all precursors. The wider the Q1 window, the more complex the MS2 spectrum.  

DIA elegantly bypasses some of the fundamental limitation of DDA workflows (limited coverage, dead-time to process MS1 scans and decide what to fragment, avoiding isotopes and adducts, triggering at the peak apex, avoiding background, ...) but comes with new challenges in data processing. MS2 must be extracted to support the identification of features (i.e. of the peaks discovered in the MS1xRT space), but need to be clean up to remove MS2 fragments that originate from a neighboring precursors with similar m/z and RT. **Because of the nature of the fragments, this is a step in which proteomics and metabolomics must adopt different strategies**. 

One strategy is to quantify the correlation over time between the precursor intensity (the EIC of MS1 scans) with the profiles of the fragments from MS2. This works with peptides, but bears important risk in metabolomics and lipidomics. EIC correlation filtering tends to remove diagnostic fragments that are common to a class, e.g. the 184.07 for PCs, which elute as a continuum giving rise to a plateau of 184 fragments. Applying a too stringent cutoff on the EIC correlation removes a key diagnostic fragment and leads to a misannotation.

Additional criteria are necessary next to EIC correlation. Next to ion mobility (which we don't support), **ZTScan** offers an orthogonal way of filtering fragments based on MS2 data. Instead of hopping between window in discrete jumps, in ZTScan the isolation window moves continouosly across the mass range of interest collecting MS2 spectra with small steps in the Q1 isolation window. This generates a triangular envelope in the intensity of fragments, with a maximum aligned with the m/z of the precursor, i.e. when its transmission through Q1 into the collision cell is the best. This "triangular" envelope across neighboring MS2 spectra allows to assess the alignment of fragments with the precursor.

Calculating the correlation with the precursor and the "Q1 triangularity" for one fragment requires to process a large number of neighboring scans, both MS1 and MS2: slicing spectra, aligning, correlating, .... Considering that a single sample might include 10'000 features, and for each features it's common to have 10-100 fragments, the operation may have to be repeated up to 1 Mio time for each single sample. It can be very costly, both in terms of computational time and memory requirements.

Since none of the commonly used metabolomics sowftare was able to swiftly process ZTScan data (see hours of waiting time, crashing, memory issue, ...), we set out to provide a more fast, scalable, and yet quantitative alternative.


## What's in the box?

MASSter provides several special functionalities to analyze ZTScan data:
* We embedded quantitative metrics to score how each individual MS2 fragment is correlated to the precursor intensity in MS1 scans (`eic_corr`) or with the Q1-isolation window across MS2 scans (`q1_ratio`, a measure of "triangularity"). These are calculated during processes, and stored. Only at the moment of exporting MS2 spectra with `export_mgf()`, the user can decide whether and how to filter MS2 fragments.  
* To calculate `eic_corr`a d `q1_ratio`, MASSter automatically pulls profile data MS1 and MS2 scans, calculate centroids, aligns them, and estimate the metrics. Despite having typically 100'000s of MS2 fragments to score, we optimized the procedure to take < 1 min (normally) for each file.
* Beyond speed, we also optimized for low memory usage. ZTScan files are much larger, and include 100'000s of MS2 spectra (up to 1 Mio). Nevertheless, the memory demand is comparable to that of a DDA file. This allows to analyze multiple samples in parallel, and run the Wizard without special adjustments.
* MASSter works directly on raw data: wiff or wiff2. There is no need to convert to large mzML files before processing.
* Beyond mere processing, we also embedded some special plots tailored to ZTScan data.

**Note: the analysis of ZTScan (and DIA in general) data is matter of research. We continuously test, optimized, and hopefully improve the results.** It's possible that results will change across MASSter version and, therefore, you might want to pin it in your environment. IF you use the Wizard (recommended!!), a `pyproject.toml` will be automatically created to control the environment.

We first describe the functionalities for a single file. Note: you might want to first read how MASSter analyzes single files in general. It's not a precondition, but it helps understanding the steps. Later, we explain how to achieve the same in the Wizard.

## Analysis of a single ZTScan file

**The only important thing you have to do add `type='ztscan'` when creating the Sample. This is it!** 

We illustrate this with an example file (PS: The file is way to large to be attached to this repository). A summary script is at the end.

A file with >100'000 MS scans is loaded in 20 sec. In this time, all MS1 scans have been newly centroided

![ZTScan example](https://github.com/zamboni-lab/masster-dist/wiki/pics/f1.png)




Figure 1 — Example ZTScan overview: MS1 feature map with MS2 overlays and Q1 triangular envelopes.




```python
from masster import Sample

sample = Sample("ztscan_data.mzML")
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
