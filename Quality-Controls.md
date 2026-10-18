## Preamble

Every feature that MASSter detects, and every consensus feature that a `Study` builds from them, carries a set of *quality-control* (QC) columns. They are all named `qc_*` (older files that use `chrom_*` or `oddity` are renamed automatically when loaded, and the old names are still accepted by the `select`/`filter` helpers).

QCs answer different questions:

- **Is this a real, well-shaped chromatographic peak?** → `qc_coherence`, `qc_sanity`, `qc_gaussianity`, `qc_prominence_sc`
- **Is the integration window correct?** → `qc_area_diff_*`
- **Is the feature reproducible across samples?** → `number_samples`, `qc_cv`, `qc_dratio`, `qc_drift`, `qc_to_blank`
- **Is the MS2 spectrum clean?** → `ms2_prec_purity`
- **Is something off?** → `qc_oddity` (bad shape for a consensus feature; different from its linked peaks for a feature)
- **Is it good enough to trust?** → `stars` (a summary of the above)

**Important:** none of these numbers is a probability or a calibrated score. They are *relative indicators* meant to rank, filter, and spot problems. The sensible cutoffs depend on your chromatography and instrument, so look at the distributions (e.g. in the [Dashboard](Tutorial-Dashboard)) before filtering.

## Where QCs live

| Object | Table | QC columns |
|---|---|---|
| `Sample` | `features_df` | `qc_coherence`, `qc_sanity`, `qc_gaussianity`, `qc_prominence_sc`, `qc_area_diff_*`, `ms2_prec_purity` |
| `Study` | `features_df` | the same, **recomputed on the integration window** (after `integrate()`), plus `qc_oddity`, `qc_oddity_reason` |
| `Study` | `consensus_df` | `qc_*` (means over the member features), `number_samples`, `number_ms2`, `qc_cv`, `qc_dratio`, `qc_drift`, `qc_to_blank`, `ms2_prec_purity`, `qc_oddity`, `qc_oddity_reason`, `stars` |
| `Study` | `samples_df` | `num_features`, `num_ms1`, `num_ms2` |

All QC columns are rounded to 3 decimals (`qc_oddity` to 4). A *null* means "undefined" (for example, the peak was too short to compute it); null values are skipped by averages and by the filters.

## Chromatographic QCs of a feature

These are computed from the extracted-ion chromatogram (EIC) of the feature, i.e. the intensity of its m/z as a function of retention time, inside the *feature window* (`rt_start` … `rt_end`).

In a `Sample`, they are computed by `find_features()`. In a `Study`, `integrate()` (and `consensus_qualify()`) **recompute them on exactly the window that was integrated**, so each QC describes the area it belongs to. The definitions are the same in spirit, but the Study version works on the raw points of the window (no smoothing), so the numbers differ slightly between `sample.features_df` and `study.features_df`.

### `qc_coherence`
- **What:** smoothness and uniqueness of the peak: *one* clean maximum, without jagged noise or shoulders.
- **How (Sample):**
  1. smooth the EIC in the window with a Gaussian filter (σ = max(1, n/10) points, n = points in the window);
  2. count the zero-crossings of the first derivative (= the number of up/down turns);
  3. the first 2 are free, then the tolerance grows with the window length (2 + n/50): `smoothness = max(0, 1 − (zc − 2) / (2 + n/50))`;
  4. multiply by the *dominance* of the main peak (its prominence divided by the sum of the prominences of all local maxima in the window);
  5. multiply by a *width boost* `1 + 0.3·tanh((width_s − 15)/10)` that compensates the bias of narrow peaks to score higher.
- **How (Study, `integrate`):** `1 − zero_crossings / (n − 3)` on the raw (unsmoothed) points of the integration window, floored at 0.
- **Range:** 0 → ~1 (the width boost may push values of broad, perfect peaks slightly above 1).
- **Meaning:** low = noisy, split, or multi-peak signal (typically noise, co-eluting compounds, or an incorrect window). The default `find_features()` cutoff is `chrom_coherence=0.0` (off); `consensus_qualify()` requires ≥ 0.3.

### `qc_sanity`
- **What:** does the peak look like a peak? A proper peak rises to the apex and falls afterwards, and starts and ends at a similar (low) level.
- **How:** `sanity = monotonicity × boundary_balance`, and, in the Study, `× dominance`:
  - *monotonicity* = 1 − (number of points that go down before the apex or up after it) / (number of steps);
  - *boundary balance* = `1 − |I_start − I_end| / I_apex`, clipped to [0, 1]. A peak that is cut on one side, or that sits on a slope, scores low;
  - *dominance* = share of the main sub-peak in the summed prominences of the window (Study only).
  - If the apex lies on the edge of the window, sanity is 0.
- **Range:** 0–1.
- **Meaning:** low sanity = ragged, truncated, or asymmetric-baseline peaks, or a window that does not bracket the peak.

### `qc_gaussianity`
- **What:** how Gaussian the peak is.
- **How:** Pearson correlation between the EIC in the window and a **bi-Gaussian** built from the data itself: same apex height and RT, with σ on each side estimated from the half-maximum width of that side (linear interpolation; if the signal never drops below half maximum on one side, the distance to the window edge is used). Negative correlations are set to 0.
- **Range:** 0–1.
- **Meaning:** close to 1 = textbook peak (fronting and tailing are tolerated because each side has its own σ). Low = flat-topped, plateau-like, multi-modal or spiky signals. It is blind to absolute intensity.

### `qc_prominence_sc`
- **What:** scaled prominence, `prominence / local_baseline × dominance`, where *prominence* is the (scipy) topographic prominence of the main peak (height of the apex above the higher of the two surrounding valleys, searched only in the neighborhood of the feature).
- **Local baseline** (policy `conservative`, the default): the maximum of (i) the contour baseline (apex height − prominence), capped at 2× the flank baseline so a slowly decaying tail cannot inflate it, (ii) a low quantile (25 %) of the flanks just outside the peak core, and (iii) the MS1 background estimated for the sample.
- **Meaning:** a **local signal-to-noise ratio**, independent of the absolute intensity scale: how far the peak stands out of its own background. The default `find_features()` cutoff is `chrom_prominence_scaled=2.0`. In a consensus feature, `qc_prominence_sc` is the mean of the members.

### `qc_area_diff_*` (window-fit QCs)
- **What:** is the integration window too tight? They measure the **relative area gained when the window is widened**.
- **How:** for a window of width *w*:
  - `qc_area_diff_10`, `_20`: both sides are moved out by 10 or 20 % of *w*; value = `(A_wide − A) / A` using plain trapezoid areas (no baseline).
  - `qc_area_diff_left_N`, `qc_area_diff_right_N` (N = 10, 20): only one side is widened, on the baseline-subtracted signal (flat baseline = 10th percentile of the flanks). Undefined if the baseline-subtracted area is negligible (< 2 % of apex × width).
- **Meaning:** ≈ 0 = the window captures the peak, nothing relevant lies outside. Large = signal continues beyond the boundaries (truncated peak, or a peak on a drifting baseline). The `left`/`right` versions tell **which** boundary is too tight. In `consensus_df` the columns are the mean over members, with the suffix `_mean` (e.g. `qc_area_diff_20_mean`). `consensus_qualify()` requires `qc_area_diff_20_mean ≤ 0.3` and `left/right_20_mean ≤ 0.2`. Re-integrating with `integrate(boundary_refine="area")` lowers the values of features with a tight window.

### Related per-feature columns
- `rt_delta`: width of the feature window (`rt_end − rt_start`, seconds). `find_features()` removes features narrower than `rt_delta_min` (default 2 s, or `chrom_fwhm` if smaller) unless their `qc_prominence_sc` exceeds `rt_guard` (default 20), which protects tiny but very intense spikes.
- `iso`: isotopologue index (0 = monoisotopic), see `find_iso()`.
- `ms2_scans`: MS2 scans linked to the feature (`find_ms2()`).

### `ms2_prec_purity`
- **What:** how clean the isolation window of the feature's MS2 is: the share of the MS1 intensity inside the isolation window that belongs to the precursor and its +1/+2 ¹³C isotopes.
- **How:** computed by `find_ms2()` for the best linked MS2 scan (the one closest to the apex), on the MS1 scan of the same cycle. The isolation window comes from the raw file (`prec_mz_min`…`prec_mz_max`; ± 0.5 Da if the file does not store it); precursor and isotope peaks are matched within 10 ppm (at least 2 mDa). Null when the window holds no MS1 signal.
- **Range:** 0–1. In `consensus_df`: the median over the members that have MS2.
- **Meaning:** 1 = only the precursor was isolated; 0.5 = half of the ions that reached the collision cell came from something else, so the MS2 spectrum is likely **chimeric** (fragments of co-isolated compounds). Low purity is a warning for MS2 annotation. Wide windows (DIA, SWATH) have low purity by construction. Old `.sample5` files have it only after re-running `find_ms2()`.

## Study-level QCs (consensus features)

A consensus feature groups the features of the same compound across samples. Its QCs therefore also describe *reproducibility*.

### `number_samples` (and `number_ms2`)
- **What:** number of different samples in which the consensus feature has been detected (members from the merge, before gap filling), and the total number of MS2 scans linked to those members (`number_ms2`).
- **Meaning:** the simplest and often most powerful QC. A real compound present in a group of replicates should appear in (nearly) all of them; singletons are frequently noise. Filter with `consensus_select(samples=...)` or `samples_min` in `consensus_qualify()`; if `samples_min` is a float in [0, 1] it is interpreted as a fraction of the number of samples.
- **Caution:** biologically absent compounds are legitimately found in few samples. That is why `qc_oddity` does not use `number_samples`.

### Mean QCs: `qc_sanity`, `qc_coherence`, `qc_gaussianity`, `qc_prominence_sc`, `qc_*_mean`
- **What:** the arithmetic mean over the member features of the corresponding per-feature QC (null values are skipped).
- **Naming:** `qc_sanity`, `qc_coherence`, `qc_gaussianity` and `qc_prominence_sc` keep the plain name; the others have a suffix (`qc_area_diff_*_mean`, `rt_delta_mean`, `iso_mean`).
- **When computed:** initially at `merge()` from the Sample values, then **overwritten by `integrate()`** with the values from the integration window (and refreshed by `consensus_qualify()` when needed).
- **Meaning:** a consensus feature is only as good as its typical member. Because they are means, a few very bad members can be hidden, which is what `qc_oddity` at the feature level helps to see.

### `qc_cv`
- **What:** relative standard deviation (std / mean) of the integrated peak area (`chrom_area`) across the samples of type `qc` when the study has any; otherwise across the samples of type `qc` or `sample` (blanks are always excluded). Computed by `consensus_qualify()`; null if there are fewer than two such samples or the mean is ~0.
- **Meaning:** reproducibility of the quantification: low CV in pooled QC injections is the classic criterion for a trustworthy feature. Without QC samples the CV also contains true biological variation, so use more tolerant cutoffs. It is **off by default** (`cv_max=0`) because the sample types must be assigned.

### `qc_dratio`
- **What:** dispersion ratio (D-ratio, Broadhurst et al. 2018): standard deviation of the area in `qc` samples divided by the standard deviation in biological (`sample`) samples. Null without at least two samples of each type.
- **Meaning:** how much of the variation of a feature is technical. ≪ 1 = the biological variation dominates, the feature is informative even if its QC CV is not tiny; ≈ 1 or more = the feature varies as much in the pooled QC as across samples, i.e. it is measurement noise. Common cutoffs are 0.5 (strict: 0.4).

### `qc_drift`
- **What:** relative change of the area of the `qc` samples over the injection order (`sample_sequence`): slope of a linear fit × the sequence span ÷ the mean QC area. Signed: 0.3 = +30 % from the first to the last QC, −0.2 = −20 %. Needs at least 3 QC samples.
- **Meaning:** instrument drift (sensitivity loss, column ageing, contamination build-up) for that feature. Large values call for drift correction (`normalise()`); features that drift much more than the study's typical feature are suspicious.

### `qc_to_blank`
- **What:** mean area in `qc`/`sample` injections divided by the mean area in `blank` injections (null if either group is absent).
- **Meaning:** signal-to-blank. ≈ 1 means the feature is also in the blank, hence contamination or carry-over; values ≫ 1 are real signal.

### `qc_oddity` and `qc_oddity_reason`
Both `consensus_df` and `study.features_df` have a `qc_oddity` score (0–1, higher = more odd) and a `qc_oddity_reason` column naming the metric that contributed most (empty when nothing is odd). They are computed by `consensus_qualify()` and answer two different questions:

- **consensus:** *is the peak shape bad?* (noise, low coherence, asymmetry, truncation, ...)
- **feature:** *does this peak differ from the peaks linked to it in the other samples?*

**How the score is built.** Each metric is converted into a *badness* between 0 and 1 using two fixed anchors: 0 at a "good" value, 1 at a "bad" value, linear in between (on a log scale for ratios such as the scaled prominence). Missing values count as 0 (no evidence). The badnesses are then combined as `1 − Π(1 − 0.5·b)`, so:

- one completely bad metric → 0.5
- two completely bad metrics → 0.75, three → 0.875, ...
- several mildly bad metrics add up too.

Because the anchors are absolute, the scores are comparable across studies: a clean study has few odd features, a noisy one has many. `oddity ≥ 0.5` reads as "at least one metric is clearly bad".

#### Consensus level: odd shape
Measured on the **median of the detected members** (gap-filled members mostly integrate noise and would hide the real shape; the consensus means are used only as a fallback).

| Metric | Good (b = 0) | Bad (b = 1) | Captures |
|---|---|---|---|
| `qc_coherence` | 0.4 | 0.1 | noise, split peaks |
| `qc_sanity` | 0.3 | 0.05 | non-monotonic, unbalanced, multi-peak |
| `qc_gaussianity` | 0.8 | 0.3 | non-Gaussian shape |
| `qc_prominence_sc` | 5 | 2 | low local signal-to-noise (log scale) |
| `qc_area_diff_20` | 0.2 | 0.6 | window too tight / drifting baseline |
| `qc_area_diff_left_20`, `qc_area_diff_right_20` | 0.1 | 0.4 | one boundary too tight (asymmetry) |
| `qc_cv` (only if the study has `qc` samples) | 0.2 | 0.5 | poor reproducibility in QC injections |

`number_samples`, RT and m/z position are deliberately **not** used: rare features and unusual masses or retention times are not bad per se.

#### Feature level: differs from its linked features
Each feature is compared with the **detected** features of the same consensus feature in the other samples (their median):

| Metric | Good (b = 0) | Bad (b = 1) |
|---|---|---|
| RT shift, in reference peak widths | 0.25 | 1.0 |
| width ratio, max(w/w_ref, w_ref/w) | 2× | 5× (log scale) |
| m/z deviation, in multiples of the study's typical deviation (median ppm over detected features, ≥ 1 ppm) | 5× | 10× |
| each shape metric above (no `qc_cv`) | only the part that is **worse** than the siblings counts | |

- A peak that is *better* than its siblings is not odd.
- Features that are not mapped to a consensus feature, or that have no other detected member to compare with, score 0.
- Gap-filled features are compared with the detected ones too, so a filled window that contains only noise (coherence 0, no peak) scores high. Filter on `filled == False` to look only at detected peaks.
- It is a good first stop to find the sample responsible for a poor consensus feature: RT-shifted, broadened, mass-shifted or noisier than in the other samples.

#### Use
```python
study.consensus_select(oddity=0.5)        # keep 0 <= oddity <= 0.5
study.consensus_filter(oddity=0.5)        # remove the others (modifies the study)
study.consensus_df.filter(pl.col("qc_oddity_reason") == "qc_coherence")
study.features_df.filter(~pl.col("filled") & (pl.col("qc_oddity") >= 0.5))
```

### `stars`
- **What:** a 0–4 summary written by `consensus_qualify()`.
- **How:** start from 0. **+1** if *all* numeric QC criteria pass (null metrics are skipped); then, only if +1 was earned, **+1** if the feature has an MS1 identification and **+2** if it has an MS2 identification (`id_source`).
- **Default gates:** `coherence_min=0.3`, `area_diff_max=0.3` (on `qc_area_diff_20_mean`), `area_diff_side_max=0.2` (left and right). Disabled by default: `sanity_min=0`, `prominence_scaled_min=0`, `samples_min=0`, `cv_max=0`. All of them can be passed to `consensus_qualify()`.
- **Meaning:** a quick "trust level" of a consensus feature that combines peak-shape quality (1 star) with identification evidence (up to 3 more). In two test studies, the default gates kept about 35–40 % of the consensus features, and the kept ones had a clearly lower replicate CV than the rejected ones.

## Sample-level counts (`samples_df`)
Simple counters stored when a sample is added to a `Study`, useful to spot a failed injection or a sample with an unusual number of features:
- `num_features`: number of features detected in the sample;
- `num_ms1`: number of MS1 scans;
- `num_ms2`: number of MS2 scans (0 means no fragmentation data; such samples are skipped by MS2-related steps).

## DIA/ZTScan fragment QCs
Besides the feature-level QCs above, DIA/ZTScan data have **fragment-level** metrics (`eic_corr`, `q1_ratio`) that score each MS2 fragment against its precursor. See [Tutorial: ZTScan](Tutorial-Processing-ZTScan-data).

## Using the QCs

```python
import polars as pl

# --- Sample: filter features on shape QCs ---
sample.features_filter(coherence=0.4, prominence_scaled=2.0)  # keep features that pass
good = sample.features_select(sanity=0.5, gaussianity=0.6)    # return a DataFrame, do not modify

# or, directly in polars
sample.features_df.filter(
    (pl.col("qc_coherence") > 0.5) & (pl.col("qc_prominence_sc") > 5)
)

# --- Study: compute the consensus QCs and the stars ---
study.integrate()                 # chromatographic QCs recomputed on the integration window
study.consensus_qualify()         # qc_cv, qc_dratio, qc_drift, qc_to_blank, ms2_prec_purity, qc_oddity, stars
study.consensus_qualify(coherence_min=0.5, samples_min=0.8, cv_max=0.3)  # stricter

# --- Study: select / filter ---
study.consensus_select(samples=10, coherence=0.4, oddity=0.5)   # returns a DataFrame
study.consensus_filter(oddity=0.5)                              # removes odd-shaped features
study.consensus_df.filter(pl.col("stars") >= 2)
```

## Quick reference

| Column | Level | Range | Good | What it flags |
|---|---|---|---|---|
| `qc_coherence` | feature, consensus (mean) | 0–~1 | high | noisy, split, multi-peak signal |
| `qc_sanity` | feature, consensus (mean) | 0–1 | high | non-monotonic, truncated, unbalanced peak |
| `qc_gaussianity` | feature, consensus (mean) | 0–1 | high | non-Gaussian shape (plateau, spikes) |
| `qc_prominence_sc` | feature, consensus (mean) | ≥ 0 | high (> 2) | low local signal-to-noise |
| `qc_area_diff_N` (`_left_N`, `_right_N`) | feature, consensus (mean) | ≥ 0 | ≈ 0 | integration window too tight |
| `number_samples` | consensus | integer | high | feature seen in few samples |
| `number_ms2` | consensus | integer | > 0 | no fragmentation data |
| `ms2_prec_purity` | feature, consensus (median) | 0–1 | high | chimeric MS2 (co-isolated ions) |
| `qc_cv` | consensus | ≥ 0 | low | poor reproducibility of area |
| `qc_dratio` | consensus | ≥ 0 | low (< 0.5) | technical variation as large as biological |
| `qc_drift` | consensus | signed | ≈ 0 | signal drifting over the run (QC samples) |
| `qc_to_blank` | consensus | ≥ 0 | ≫ 1 | contamination, present in blanks |
| `qc_oddity` | consensus | 0–1 | low (< 0.5) | bad peak shape (see `qc_oddity_reason`) |
| `qc_oddity` | study feature | 0–1 | low (< 0.5) | peak differs from its linked peaks in other samples |
| `stars` | consensus | 0–4 | high | summary of QC + identification |

## Retired QCs
`qc_quality` (the OpenMS feature quality, which tracks intensity at feature level and `number_samples` at consensus level), `qc_prominence` (raw prominence, tracks intensity), `qc_height_scaled` (redundant with `qc_prominence_sc`), their consensus means, and the 50 % area diffs (redundant with the 20 % ones) are no longer computed. They are dropped when older `.sample5`/`.study5` files are loaded.
