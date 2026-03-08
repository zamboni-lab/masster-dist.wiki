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

**CSV format requirements:**
- Must include columns for compound name, molecular formula, and retention time.
- The `iso="13C"` argument instructs MASSter to generate a ¹³C isotopologue series (M0, M1, M2, …, M_n) for each compound, where n is the number of carbon atoms.
- Other supported labels include `"15N"`, `"2H"`, and `"18O"`.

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
s.lib_to_features()
```

`lib_to_features()` populates `features_df` with one row per compound–adduct–isotopologue combination, using the expected m/z and the RT from the library CSV.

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

Integrate the EICs and compute per-isotopologue intensities. Setting `by_group=True` aggregates intensities across sample groups (as defined in the study metadata), which is the trick to obtain reproducible integration across isotopomers. 

```python
s.integrate(by_group=True)
```

The result is an isotopologue intensity matrix (M0, M1, M2, … × samples or groups). The values aren't normalized to 100% or 1. From this, labeling fractions and mean enrichment can be derived.

### 7. Export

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

This generates a comparison plot showing observed vs. theoretical M0, M1, M2, … intensities. Large deviations may indicate integration errors, contamination, or instrument drift.

![mdv_plot](https://github.com/zamboni-lab/masster-dist/wiki/pics/mdv_plot.png)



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
s.features_df = None
s.lib_to_features()
s.identify()

# 3. Pull EICs, integrate by isotopomers
s.fill()
s.integrate(by_group=True)

# 4. Export
s.export_excel()

# 5. Optional: plot deviations for unlabeled sample
s.plot_mdv_error()
```
