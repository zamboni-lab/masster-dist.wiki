# Tutorial: Study Analysis

This tutorial covers the complete workflow for analyzing multiple LC-MS/MS samples with the Study class.

## Loading Data

A Study object is initiated using `Study()`, and stored to a variable (here: `mystudy`). Note that it's capital S to indicate a class. The Study class manages multiple samples for comparative analysis across LC-MS runs.

### Starting and loading data

```python
import masster

# Initialize study with a folder for results
mystudy = masster.Study(folder="my_study_results")

# Load multiple samples (folder path or glob pattern)
mystudy.add("path/to/samples/*.wiff")  # also supports *.mzML, *.raw, *.sample5

# Add specific files
mystudy.add_sample("sample1.wiff")
mystudy.add_sample("sample2.wiff")

# Optional: add/override sample metadata (recommended for downstream plots & stats)
import pandas as pd
metadata_df = pd.DataFrame(
    {
        "sample_name": ["sample1", "sample2"],
        "sample_group": ["control", "treatment"],
        "sample_type": ["sample", "sample"],
    }
)
mystudy.metadata_import(metadata_df)
```

**Note about polarity:** Polarity is handled via study/sample parameters and is particularly relevant for identification (adduct sets, library generation). If you want automated polarity detection and an end-to-end workflow, use the Wizard.

### MASSTer's native study format: *.study5

The `*.study5` file format stores all study information including samples, consensus features, alignment results, and processing history. It's based on HDF5 and optimized for large multi-sample datasets.

To load a previously processed study:

```python
mystudy = masster.Study("processed_study.study5")  # Loads automatically
# or
mystudy.load("processed_study.study5")
```

### Examining Study Data

Check what's in your Study:

```python
mystudy.info()  # Comprehensive overview
```

See processing history:

```python
mystudy.history  # Dictionary of processing steps
```

## Sample Processing

Before merging samples into consensus features, each sample needs to be processed individually. This typically means running feature detection on raw data.

### Processing all samples

```python
# Process each sample - this may take time for large studies
for sample_uid in mystudy.samples_df["sample_uid"]:
    sample = mystudy.get_samples(sample_uid)

    # Run core sample processing
    sample.find_features(noise=50, chrom_fwhm=2.0)  # adjust noise for your instrument
    sample.find_adducts()
    sample.find_ms2()

    print(f"Sample {sample_uid}: {len(sample.features_df)} features detected")
```

Note: If samples are already processed and saved as `*.sample5` files, you can load them directly:

```python
mystudy.add("path/to/processed/*.sample5")
```

### Quality filtering before alignment

It's recommended to filter poor-quality features before alignment:

```python
# Filter features with poor chromatographic quality
mystudy.features_filter(mystudy.features_select(
    chrom_coherence=0.1,           # minimum peak shape quality
    chrom_prominence_scaled=1.0    # minimum peak prominence
))
```

## Feature Alignment

Feature alignment corrects retention time shifts between samples to ensure that features representing the same compound can be properly matched across samples.

### Understanding alignment

LC-MS runs often have slight RT shifts due to column aging, temperature variations, instrument drift, or matrix effects. Alignment corrects these systematic shifts using common features as reference points.

### Basic alignment

```python
# Align all samples (uses pose clustering algorithm by default)
mystudy.align(
    algorithm="kd",     # 'pc' for pose clustering, 'kd' for KD-tree
    rt_tol=2.0,       # RT tolerance in seconds
    mz_max_diff=0.02   # m/z tolerance in Da
)

print("✅ Alignment complete")
```

### Validating alignment

```python
# Check alignment results
mystudy.plot_alignment()      # Visual inspection
mystudy.plot_rt_correction()  # RT correction plot
```

## Merging (Consensus Features)

Merging groups similar features across aligned samples to create consensus features representing the same chemical entity.

### Basic merging

```python
# Merge with default parameters (recommended for most users)
mystudy.merge()

print(f"✅ Merging complete: {len(mystudy.consensus_df)} consensus features")
```

The default method is now "kd" (KD-tree) which works well for most studies. It uses the parameters from `merge_defaults()`:
- **method**: "kd" (KD-tree, recommended)
- **min_samples**: 2 (minimum samples required per consensus feature)
- **rt_tol**: 5.0 seconds (RT tolerance for grouping)
- **mz_tol**: 0.05 Da (m/z tolerance for grouping)

### Advanced merging

```python
# Merge with custom parameters
mystudy.merge(
    method="kd",          # Algorithm: 'kd', 'qt'
    min_samples=10,       # More stringent: require ≥10 samples
    chunk_size = 1000,    # increase chunk size to force single-chunk merge (might never finish)
    threads=8             # Parallel processing (chunked methods)
)
```

### Method selection

- **kd**: Fast KD-tree algorithm, good for most studies
- **qt**: Quad-tree algorithm, alternative approach
- **kd_chunked**: Memory-efficient for large studies (>1000 samples)
- **qt_chunked**: Alternative chunked approach

For studies with >500 samples, use chunked methods:

```python
mystudy.merge(
    method="kd_chunked",
    chunk_size=500,
    threads=8
)
```

## Gap Filling

Gap filling identifies and quantifies features that were detected in some samples but missed in others. It extracts chromatograms from raw data at the m/z and RT of consensus features.

### Basic gap filling

```python
# Fill missing data for all consensus features
mystudy.fill()
```

The defaults are in `fill_defaults()`. Key parameters:
- **min_samples_rel**: Minimum fraction of samples (0.0 = fill all, 0.2 = fill if ≥20% have feature)
- **min_samples_abs**: Minimum absolute number of samples (default: 5)
- **mz_tol**: m/z tolerance for extracting chromatograms (0.05 Da default)
- **rt_tol**: RT tolerance for extracting chromatograms (10.0 s default)

## Quantification

Quantification at the study level is based on the area of the EIC of the precursor. This is different than in most untargeted software, which typically take the height of the peak detected during peak picking. This procedure increases the precision of quantification, also in the case of gap-filled data.

Integration starts from the boundaries defined in the consensus features and, for each individual chromatograms, it seeks the closest valley left and right. The limits are then stored in `study.features_df['rt_start','rt_end']`.

```python
# Integrate
mystudy.integrate()
# Obtain data in a pivot table:
mystudy.get_consensus_matrix()
```

## Visualization
To quickly explore data, we added a dashboard. It will oppen in a browser, and offers multiple views on data and plots. The dashboard is not meant to replace processing. 

Notably, **the dashboard is the simplest option to manually review the quantification** of features based on EICs. It allows to adjust the integration boundaries, both at the consensus feature level and for individual traces. These changes are returned when the dashboard is closed, or can be saved to a new study5 file.

```python
mystudy.dashboard()
```
It will launch the browser, and hold on until the dashboard is closed. It can be interrupted with e.g. CTRL-C, but the modifications will be lost.

![dashboard](https://github.com/zamboni-lab/masster-dist/wiki/pics/dashboard.png)

## Data Export

### Saving the study

```python
# Save complete study to .study5 format
mystudy.save("complete_study.study5")

# Save just consensus features
mystudy.save_consensus("consensus_only.study5")
```

### Export formats

MASSTer provides multiple export formats for downstream analysis:

```python
# Export consensus features to Excel
mystudy.export_excel("consensus.xlsx")

# Export to Parquet (efficient for large datasets)
mystudy.export_parquet("consensus.parquet")

# Export MS2 spectra for identification
mystudy.export_mgf("study_ms2.mgf")

# Export to mzTab format
mystudy.export_mztab("study.mztab")

# Export processing history
mystudy.export_history("history.json")

# Export acquisition parameters (MS and LC methods)
mystudy.export_acquisition("acquisition.json")
```

### Creating feature matrices

```python
# Get consensus feature intensity matrix (samples × features)
matrix = mystudy.get_consensus_matrix()

# Export to CSV for statistical analysis
matrix.write_csv("feature_matrix.csv")
```

## Plots and Visualization

### 2D feature maps

```python
# Plot consensus features across m/z and RT
mystudy.plot_consensus_2d()

# Customize the plot
mystudy.plot_consensus_2d(
    filename="consensus_map.html",
    markersize=6,
    cmap="viridis"
)
```

### Sample comparison plots

```python
# Plot all samples overlaid
mystudy.plot_samples_2d()

# Plot specific samples
sample_uids = [1, 2, 3]  # Replace with your sample UIDs
mystudy.plot_samples_2d(samples=sample_uids)
```

### Chromatogram plots

```python
# Total ion chromatogram for all samples
mystudy.plot_tic()

# Base peak chromatogram
mystudy.plot_bpc()

# Extracted ion chromatogram for specific m/z
mystudy.plot_eic(mz=200.15, mz_tol=0.01)

# Plot specific consensus feature chromatogram
mystudy.plot_chrom(consensus_uid=123)
```

### Statistical and quality plots

```python
# Consensus feature statistics
mystudy.plot_consensus_stats()

# Alignment quality plots
mystudy.plot_alignment()
mystudy.plot_rt_correction()

# Principal component analysis
mystudy.plot_samples_pca()

# UMAP analysis
mystudy.plot_samples_umap()
```

## Complete Workflow Example

Here's a complete workflow from loading to export:

```python
import masster

# Initialize study and load data
mystudy = masster.Study(folder="metabolomics_study")
mystudy.add("raw_data/*.wiff")

# Process samples (if needed)
for sample_uid in mystudy.samples_df["sample_uid"]:
    sample = mystudy.get_samples(sample_uid)
    sample.find_features(noise=1e4)  # Adjust for your instrument
    sample.find_adducts()
    sample.find_ms2()
    sample.save()

# Quality filter
mystudy.features_filter(mystudy.features_select(chrom_coherence=0.1))

# Core workflow
mystudy.align()               # Align retention times
mystudy.plot_alignment()      # Check alignment quality
mystudy.merge()               # Create consensus features
mystudy.fill()                # Fill missing data
mystudy.integrate()           # Integrate peak areas

# Remove non-integratable consensus features (low sanity, low coherence)
mystudy.consensus_filter(mystudy.consensus_select(sanity=0.2,coherence=0.2))

# Export results
mystudy.save()
mystudy.export_excel()
mystudy.export_mgf()

# Visualization
mystudy.plot_consensus_2d(filename="consensus_map.html")
mystudy.plot_samples_pca(filename="pca_analysis.html")

print(f"Study complete: {len(mystudy.consensus_df)} consensus features")
```

## Next Steps

- See [Tutorial: Identification](Tutorial-Identification) for compound identification workflows
- See [Tutorial: Compare Two Samples](Tutorial-Compare-Two-Samples) for differential analysis
- See [Visualization](Visualization) for advanced plotting options
