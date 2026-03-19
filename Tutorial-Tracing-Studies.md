# Tutorial: Tracing Studies

This tutorial covers how to analyze stable-isotope tracing experiments in MASSter. Tracing studies use isotopically labeled substrates (e.g. uniformly ¹³C-labeled glucose) to track carbon redistribution through metabolic pathways. MASSter supports targeted extraction and integration of isotopologue envelopes (M0, M1, M2, …).

The workflow applies to both **Sample** and **Study** objects (referred to as `s` below). For multi-sample tracing experiments, run on a `Study` to get group-level isotopologue tables.

---

## Overview

A tracing study workflow differs from a standard untargeted analysis in two key ways:

1. **Targeted, library-driven**: compound identities and retention times are known in advance and loaded from a CSV library. Feature detection is bypassed — features are constructed directly from library entries.
2. **Isotopologue-aware integration**: after filling EICs for each isotopologue, integration is performed per isotopomer group to produce labeling fractions (M0, M1, M2, …).

High-level steps:

1. Load a compound library from CSV (with RT and isotope label)
2. Filter to relevant adducts
3. Propagate library to features (targeted mode)
4. Run identification
5. Fill EICs per isotopologue
6. Integrate by isotopomer group
7. Export results to Excel

---

## Step-by-step workflow

### 1. Load the library

Load a CSV file containing known compounds with their expected retention times. The `iso` parameter tells MASSter which isotope label was used in the experiment so it can compute the correct isotopologue m/z series.

The key difference is to add `iso="13C"` to the parameters. This will instruct the function to add isotopomers to the library, organized by groups to ensure that integration will be reproducible across all traces.

```python
# Read compounds from CSV with retention time
s.lib_load(r".\libs\hilic\hilic_v1.csv", iso="13C")
```

**What happens internally:**

For each compound with `n` carbon atoms, MASSter creates `n+1` library entries:
- **iso=0**: Original compound (M+0, no ¹³C)
- **iso=1**: One ¹³C isotope (+1.00335 Da)
- **iso=2**: Two ¹³C isotopes (+2.00670 Da)
- **iso=3**: Three ¹³C isotopes (+3.01005 Da)
- … up to **iso=n**: n ¹³C isotopes (+n × 1.00335 Da)

All isotopomers of the same compound share the same **`quant_group`** identifier, which links them together for downstream analysis.

**Example** — glucose (C6H12O6):

| Entry | iso | Mass Shift   | Description         |
|-------|-----|--------------|---------------------|
| 1     | 0   | +0.00000 Da  | M+0 (unlabeled)     |
| 2     | 1   | +1.00335 Da  | M+1 (one ¹³C)       |
| 3     | 2   | +2.00670 Da  | M+2 (two ¹³C)       |
| …     | …   | …            | …                   |
| 7     | 6   | +6.02010 Da  | M+6 (fully labeled) |

**CSV format requirements:**
- Must include columns for compound name, molecular formula, and retention time.
- The `iso="13C"` argument instructs MASSter to generate a ¹³C isotopologue series (M0, M1, M2, …, M_n) for each compound, where n is the number of carbon atoms.
- Other supported labels include `"15N"`, `"2H"`, and `"18O"`.

Example focused library:

```csv
name,formula,cmpd_id,rt
Glucose,C6H12O6,1,150.5
Glucose-6-phosphate,C6H13O9P,2,420.8
Fructose-6-phosphate,C6H13O9P,3,425.1
Pyruvate,C3H4O3,4,85.2
Lactate,C3H6O3,5,92.1
```

**Library design tips:**
1. Include only target compounds — don't generate isotopomers for the entire metabolome.
2. Use `cmpd_id` consistently — ensures proper `quant_group` assignment.
3. Validate formulas — carbon count determines the number of isotopomers generated.
4. Include retention times — improves identification accuracy.

### 2. Reduce library.

By default, `lib_load` includes numerous adducts. To avoid quantifying rare forms, it's recommended to reduce the library to the protonated/deprotonated form. 

```python
s.lib_filter(adduct=["[M+H]+", "[M-H]-"])
```

Typical choices:
- Positive mode only: `["[M+H]+","[M+NH4]+"]`
- Negative mode only: `["[M-H]-"]`
- Mixed polarity: `["[M+H]+", "[M-H]-"]`

### 3. Propagate library to features (targeted mode)

In a tracing study the compound list is known, so untargeted feature detection is not required. Instead, library entries are directly converted into feature table rows. Clearing `features_df` first ensures the feature table is built exclusively from the library.

```python
# Clear any previously detected features (optional)
s.features_df = None

# Create features from library entries
s.lib_to_consensus()
```

`lib_to_consensus()` populates `consensus_df` with one row per compound–adduct–isotopologue combination, using the expected m/z and the RT from the library CSV.

For single samples, use `lib_to_features()` to achieve the same on `features_df`.


### 4. Identify

Run identification to annotate features with compound metadata from the library. 

```python
s.identify()
```

This cross-references the feature table against the loaded library and populates identification columns (compound name, formula, adduct, etc.).

### 5. Fill EICs (essential)

Extract ion chromatograms (EICs) for every isotopologue of every feature. MASSter integrates the raw data at the expected m/z ± tolerance for each M0, M1, M2, … peak.

```python
s.fill()
```

After `fill()`, each feature row has associated EIC data for all isotopologues, ready for integration.

### 6. Integrate by isotopomer group

Integrate the EICs and compute per-isotopologue intensities. Setting `by_group=True` ensures that all isotopomers in the same group share the same integration boundaries (taken from the lightest isotope, iso=0), which is essential to obtain reproducible and comparable results across all isotopomers.

```python
s.integrate(by_group=True)
```

The result is an isotopologue intensity matrix (M0, M1, M2, … × samples or groups). The values aren't normalized to 100% or 1. From this, labeling fractions and mean enrichment can be derived.

**Why grouped integration matters:**

Without isotope grouping (`by_group=False`, the default), each isotopomer uses its own detected RT boundaries, leading to different integration windows and biased ratios:

```python
# NOT recommended for isotope tracing — different windows per isotopomer:
# iso=0: integrated 100.0–120.0 s → area=10000 (20 s window)
# iso=1: integrated 101.5–118.5 s → area=8500  (17 s window)
# iso=2: integrated 102.0–117.0 s → area=7200  (15 s window)
# → Isotope ratios may be biased by different integration windows
```

With `by_group=True`, all isotopomers share the iso=0 boundaries:

```python
# Recommended — identical integration window for all isotopomers:
# iso=0: integrated 100.0–120.0 s → area=10000 (20 s window)
# iso=1: integrated 100.0–120.0 s → area=9100  (20 s window)
# iso=2: integrated 100.0–120.0 s → area=8350  (20 s window)
# → Isotope ratios are reliable and reproducible
```

### 7. Plot data

Use ``plot_mdv()`` to inspect the measured mass-distribution vector (MDV) as stacked vertical
bars.  Each segment represents one isotopomer (M0, M1, M2, …) and its height equals the
measured MDV percentage, so the segments for a given bar sum to ~100 %.

```python
s.plot_mdv()
```
The behavior differs betweem a sample and a study.

At the sample level ``plot_mdv()`` draws one bar per identified compound, giving a quick
overview of the labeling state across the whole sample. Example for sample: 
![mdv_plot_2](https://github.com/zamboni-lab/masster-dist/wiki/pics/mdv_plot_2.png)

At the study level ``plot_mdv()`` shows one bar per sample, allowing direct comparison of
labeling across all samples for a single compound.  The ``compound`` parameter is required
and accepts either a ``cmpd_id`` or a compound name (case-insensitive substring).

```python
study.plot_mdv(
    compound="Glucose",   # cmpd_id (int/str) or name substring — required
    samples=100,          # Number of samples; list of sample IDs; None = all
    filename=None,        # Save to HTML file; None shows inline
    value_column=None,    # Abundance column to use (auto-detected if None)
    width=1000,           # Minimum plot width in pixels
    height=450,           # Plot height in pixels
)
```

You can also select by ``cmpd_id``:

```python
study.plot_mdv(compound=1)        # exact cmpd_id match
study.plot_mdv(compound="Gluc")   # case-insensitive substring of compound name
```

### 8. Export

Export all results — feature table, isotopologue intensities, identification annotations — to a structured Excel workbook.

```python
s.export_excel()
```

The output file is written to the study/sample folder and contains dedicated sheets for features, identification results, and isotopologue data.

---

## Sanity check: Plot deviation from theoretical MDVs

A useful quality-control step is to compare observed mass distribution vectors (MDVs) against their theoretical unlabeled isotope patterns. This check can be performed on any sample or study, labeled or unlabeled, and helps identify acquisition or processing issues. Run the plot function to visualize deviations:

```python
s.plot_mdv_error()
```

This generates a comparison plot showing observed vs. theoretical M0, M1, M2, … intensities for each identified compound. Large deviations may indicate integration errors, contamination, or instrument drift.

![mdv_plot](https://github.com/zamboni-lab/masster-dist/wiki/pics/mdv_plot.png)

**Sample-level parameters:**

```python
sample.plot_mdv_error(
    filename=None,      # Save to HTML file; None shows inline
    value_column=None,  # Abundance column to use (auto-detected if None)
    width=1000,         # Plot width in pixels
    height=450,         # Plot height in pixels
)
```

**Study-level parameters:**

```python
s.plot_mdv_error(
    uids=None,          # List of consensus IDs to include; None = all
    samples=100,        # Number of samples (or list of sample IDs); None = all
    filename=None,      # Save to HTML file; None shows inline
    value_column=None,  # Abundance column to use (auto-detected if None)
    width=1000,         # Plot width in pixels
    height=450,         # Plot height in pixels
)
```

The plot shows each identified compound on the x-axis and the signed % error vs. theoretical on the y-axis, color-coded by isotopomer (M0, M1, M2, …). Click legend entries to mute/unmute individual isotopomers. Hover tooltips show compound name, formula, adduct, measured and theoretical MDV %, and integration score.

At the study level, data points are colored by isotopomer fill with sample-colored outlines, so systematic per-sample deviations are easy to spot.



## Complete workflow (copy-paste template)

```python
import masster

# --- load study (or sample) ---
s = masster.Study("my_tracing_study.study5")
# or: s = masster.Sample("my_sample.wiff")

# 1. Read compounds from CSV with retention time
s.lib_load(r"D:\SW\masster-dev\libs\hilic\hilic_v1.csv", iso="13C")
s.lib_filter(adduct=["[M+H]+", "[M-H]-"])

# 2. Propagate to features for targeted identification
s.consensus_df = None
s.lib_to_consensus()
s.identify()

# 3. Pull EICs, integrate by isotopomers
s.fill()
s.integrate(by_group=True)

# 4. Export
s.export_excel()

# 5. Optional: plot deviations for unlabeled sample
s.plot_mdv_error()
```

---

## Advanced Isotope Quantification

### Calculating Isotope Enrichment (Fractional Labeling)

From the intensity matrix produced by `integrate(by_group=True)`, fractional enrichment (M+n / total) can be computed with a few Polars operations:

```python
import polars as pl

# Get features with identification info
id_df = s.get_id()
features_with_id = s.features_df.join(
    id_df.select(["feature_id", "name", "quant_group", "iso"]),
    on="feature_id",
    how="inner",
)

# Calculate total area per quant_group per sample
totals = features_with_id.group_by(["sample_id", "quant_group"]).agg(
    pl.col("chrom_area").sum().alias("total_area")
)

# Join back and calculate fractional abundance
enrichment = features_with_id.join(
    totals,
    on=["sample_id", "quant_group"],
    how="left",
).with_columns(
    (pl.col("chrom_area") / pl.col("total_area")).alias("fractional_abundance")
)
```

**Key insight:** With `by_group=True`, all isotopomers are integrated over the same RT window, making fractional abundances reliable and comparable across samples.

Validate that enrichments sum to 1.0 per compound per sample:

```python
enrichment_check = enrichment.group_by(["sample_id", "quant_group"]).agg(
    pl.col("fractional_abundance").sum().alias("total_fraction")
)
deviations = enrichment_check.filter(
    (pl.col("total_fraction") < 0.95) | (pl.col("total_fraction") > 1.05)
)
if len(deviations) > 0:
    print("WARNING: Fractional enrichments don't sum to 1.0!")
    print(deviations)
```

### Summing All Isotopomers per Compound

To calculate total isotopomer abundance (sum of M+0 + M+1 + M+2 + …):

```python
import polars as pl

# After integrate(by_group=True)
isotope_summed = s.features_df.group_by(["sample_id", "quant_group"]).agg([
    pl.col("chrom_area").sum().alias("total_isotope_area"),
    pl.col("chrom_height").sum().alias("total_isotope_height"),
    pl.col("iso").min().alias("min_iso"),
    pl.col("iso").max().alias("max_iso"),
])
```

> **Note:** Always use `integrate(by_group=True)` before summing isotopomers to ensure consistent integration boundaries.

### Accessing the Quantification Matrix

```python
# Get matrix of all features (including isotopomers)
matrix = s.get_consensus_matrix(quant="chrom_area")

# Convert to pandas for easier manipulation
matrix_pd = matrix.to_pandas()

# Export to CSV
s.export_csv()  # Creates consensus.csv with all quantification data
```

---

## Exporting and Reimporting Validated Libraries

After identifying and validating features, you may want to export the library for use in future experiments.

### Exporting with `export_lib()`

`export_lib()` provides a convenient way to export libraries with automatic filtering and RT extraction:

```python
# Export only matched entries with experimental RT (recommended)
s.export_lib("validated_lib.csv", orphans=False, rt_from_id=True)

# Export all entries without RT extraction
s.export_lib("full_lib.json", orphans=True, rt_from_id=False)

# Use default filename (creates "library.csv" in study/sample folder)
s.export_lib()
```

**Parameters:**
- `filename`: Output file path (`.csv`, `.json`, or `.mgf`). If `None`, uses `library.csv` in the study/sample folder.
- `orphans`: If `False` (default), export only lib_ids that appear in `id_df`.
- `rt_from_id`: If `True` (default), extract mean RT from `id_df`.

**Essential columns for library re-import:**
- `name`: Compound name (required)
- `formula`: Molecular formula (required for isotopomer generation)
- `rt`: Retention time in **seconds** (improves identification accuracy)
- `cmpd_id`: Compound identifier (ensures proper `quant_group` assignment)
- `smiles`, `inchikey`: Structural information (optional but recommended)

### Reimporting with Isotope Generation

When reimporting a validated library into a new experiment, use `iso="13C"` to automatically regenerate all isotopomers:

```python
# Experiment 1: Create validated library
s1 = masster.Study("./pilot_study")
s1.lib_load("hsapiens", polarity="positive", iso="13C")
s1.identify()
s1.export_lib("pilot_validated.csv", orphans=False, rt_from_id=True)

# Experiment 2: Reuse validated library
s2 = masster.Study("./main_experiment")
s2.lib_load("pilot_validated.csv", polarity="positive", iso="13C")
s2.identify()
```

The reimported library contains only validated compounds with experimental RT windows, and all isotopomers are freshly generated for the new experiment.
