# Tutorial: Sample Analysis

This tutorial covers the complete workflow for analyzing individual LC-MS/MS samples with MASSTer.

## Loading Data

A Sample object is initiated using `Sample()`, and stored to a variable (here: `mysample`). Note that it's capital S to indicate a class. Normally, we immediately load data when creating the object.

### Supported File Formats

MASSTer supports multiple mass spectrometry file formats:

- **Native vendor formats** (recommended):
  - `.wiff` / `.wiff2` - SCIEX
  - `.raw` - Thermo Fisher
  - `.d` - Agilent and Bruker (requires rawreader)
- **Open formats**:
  - `.mzML` - Open standard (use as fallback)
- **MASSTer format**:
  - `.sample5` - Native format for fast loading

**Note**: Native vendor format support (.wiff, .raw, .d) uses the `rawreader` package when available, which provides faster and more reliable data access. Install with: `pip install rawreader`

### Starting and loading data

```python
import masster
# Load SCIEX, Thermo, Agilent, or Bruker data
mysample = masster.Sample(filename="data.wiff")
# or
mysample = masster.Sample(filename="data.raw")
# or
mysample = masster.Sample(filename="data.d")

# Load open format
mysample = masster.Sample(filename="data.mzML")

# Advanced: customize parameters (logging, labeling, etc.)
from masster.sample.defaults import sample_defaults
params = sample_defaults(log_level="INFO", label="mysample")
mysample = masster.Sample(params=params)
mysample.load("data.mzML")

# Memory optimization: load only specific MS levels
mysample = masster.Sample(filename="data.wiff", cachelevel=[1])  # MS1 only
```

In the background, a Sample object uses a large number of parameters that affect processing. In normal cases, you should not change and mess up with them and therefore, we don't waste time here with a lengthy description. If you want to know what they are, you can discover them with:

```python
# create a parameter object with default values
params = masster.Sample.sample_defaults()
# or simply from an existing Sample object
mysample.parameters
```

### MASSTer's native file format: *.sample5

The `*.sample5` file format is something we created to store all information associated to a Sample across MASSTer and Python versions. It's based on HDF5, and was heavily optimized for compressed storage, fast and selective I/O, etc. This is the format that Study() requires for analyzing larger studies.

To load a previously analyzed file, use:

```python
mysample.load("processed.sample5")
```

### Examining Data

You are not sure what a Sample contains?

```python
mysample.info()
```

You want to see how a Sample was processed?

```python
mysample.history
```

## Feature Detection

Feature detection is the core process that identifies MS1 chromatographic peaks in your data. MASSTer's feature detection builds on openMS findFeatureMetabo, with additional extension to correctly deisotope and qualify data.

Feature detection has one key parameter: `noise`, which is the level of features. For TOF data, we recommend a value of 50. For Orbitrap data 1e5 or 1e4. The lower the number, the longer it will take to correctly identify peaks, and the more sporadic features will be identified.

To reduce the number of noisy features, the function also takes the parameter `chrom_peak_snr`, which sets a lower bound to the signal-to-noise. We recommend using a value of 5 (permissive, default) or 10 (strict). Additional peak filtering options are available in the following, but aren't relevant for the peak picking process (and therefore aren't discussed here).

There is one more relevant parameter: `chrom_fwhm`. It should be half of the peak width in the time dimension. We recommend using 0.5 (s) for a short gradient, and 2.0 for a 15 min gradient. When in doubt, use 0.5.

Usage:

```python
mysample.find_features(noise=50, chrom_fwhm=2.0)
```

There are many more parameters that are set in the method (see `find_features_default()`). For example, the default m/z tolerance is 0.01 Da or 10 ppm. The parameters were largely tested, and we advise against modifications because they might lead to oversegmentation and poor peak and isotope detection.

Note that deisotoping is embedded in the peak picking process. For unlabelled samples, isotopes should not be present in the list of features. In practice, however, there are always some ions (in crowded regions or in short gradients) that are not correctly recognized. We have a flagging system, that will become more relevant when multiple samples are merged to a study.

The result of feature detection is stored in a Polars dataframe named `mysample.features_df`. Every feature gets a unique UID named `feature_uid`, which can be used across MASSTer to identify the feature.

Importantly, you can obtain subsets of features using the method `features_select()`. The result is a slice of the dataframe. The selection is typically combined with a filter or a delete action. With `features_filter()`, it's possible to remove unwanted features based on specific criteria.

Usage:

```python
# show features data as Polars dataframe
mysample.features_df

# show features data as Pandas dataframe
mysample.features_df.to_pandas()

# list all columns
mysample.features_df.columns

# select a subset based on values
mysample.features_select(mz=[100,200], iso=0) # select rows with mz between 100 and 200 and isotopomer 0
mysample.features_select(inty=1e5) # select features with at least 1e5
mysample.features_select(chrom_coherence=0.2) # select features with at chrom_coherence of 0.2 or more
mysample.features_select(chrom_coherence=[-1,0.2]) # select features with at chrom_coherence of less than 0.2

# remove all features but the ones with feature_id between 100 and 105
features_of_interest = mysample.features_select(feature_id=[100, 101, 102, 103, 104, 105]
mysample.features_filter(features_of_interest)

# analyze all features with mz>800
features_of_interest = mysample.features_select(mz=[800,2000])
mysample.features_filter(features_of_interest)
# the same, but with reverse logic and delete
features_to_remove = mysample.features_select(mz=[0, 800])
mysample.features_delete(features_to_remove)

# Several criteria can be combined in features_select()
# For example: analyze all features that have poor chrom_coherence but high intensity
features_of_interest = mysample.features_select(chrom_coherence=[-1,0.2], inty=1e5)
mysample.features_filter(features_of_interest)
```

### Additional steps

After peak detection, it's common to perform three additional steps:

```python
# perform adduct detection
mysample.find_adducts()
# link MS2 scans to features
mysample.find_ms2()
# save to sample5
mysample.save()
```

This concludes the core analysis of a single sample. Note that all steps can be run using default settings. If you are interested in the details, read below.

## Adduct Detection

At the sample level, adduct detection was built starting from openMS' MetaboliteFeatureDeconvolution algorithm in C++, with multiple improvements to increase its performance and fix fundamental design flaws such as:

* Early RT filtering prevents expensive mass calculations for temporally incompatible features
* Strict mass tolerance (0.01 Da default) prevents inappropriate mass relationships
* RT constraints are properly enforced throughout the algorithm
* Connected components analysis respects both mass AND RT constraints
* Probability-based scoring for adduct assignment

### Adduct definition

To define the set of possible adducts, we stick to the same syntax of openMS. It's a list of strings with the formula, change in charge, and the relative likelihood. Note that the likelihood of non-neutral charges MUST sum to 1. Multiples of adducts are automatically generated.

The defaults are defined in `find_adduct_defaults()`:

```python
# Default for positive mode
positive_adducts = [
    "+H:1:0.65",
    "+Na:1:0.15",
    "+NH4:1:0.15",
    "+K:1:0.05",
    "-H2O:0:0.15",
]
# Define for negative mode
negative_adducts = [
    "-H:-1:0.9",
    "+Cl:-1:0.1",
    "+CH2O2:0:0.15",
    "-H2O:0:0.15",
]
```

If you are wondering what adducts are considered by the algorithm, you can use the hidden method `_get_adducts()` to obtain the list of all combinations. It will return a dataframe with all variants:

```python
mysample._get_adducts()
```

In the background, adduct detection is affected by several additional parameters (from `find_adducts_defaults`):

* adducts (list[str] | str | None): List of potential adduct strings or ionization mode ('pos'/'neg').
* charge_min (int): Minimum allowed charge state (default: -4).
* charge_max (int): Maximum allowed charge state (default: 4).
* retention_max_diff (float): Maximum RT difference in seconds (default: 1.0).
* mass_max_diff (float): Maximum mass tolerance (default: 0.01 Da).
* unit (str): Mass tolerance unit 'Da' or 'ppm' (default: 'Da').
* min_probability (float): Minimum probability threshold for adducts (default: 0.03).

### Usage

```python
# find adducts using defaults. It will try to guess the polarity from the scans (might not work in all the cases)
mysample.find_adducts()
# find adducts using defaults for positive mode.
mysample.find_adducts(adducts='pos')
# find adducts using defaults for negative mode.
mysample.find_adducts(adducts='neg')
# find adducts using custom definition
mysample.find_adducts(adducts=["+H:1:0.7","+Na:1:0.1","+NH4:1:0.2"])
```

The results are added to the `adduct_*` columns in `features_df`

## Link MS2 Scans

`find_ms2` builds a catalogue of all MS2 scans associated with the detected features. It selects what is likely the best, and stores both in dedicated columns in `features_df`.

```python
# Assign MS2 spectra to features
mysample.find_ms2()
```

The ranked list of linked MS2 spectra is saved in column `ms2_scans` (ranked means that the first is meant to be the best), and the spectra are stored `ms2_specs`. The latter is a list, and will include the best MS2 spectrum for each available energy. Spectra include many options for processing (baselining, smoothing, peak detection, centroiding, ...) and plotting. More on this later.

## Saving and Exporting

`save()` will store everything in a `*.sample5` file: MS1 data, features with spectra and chromatograms, history, etc. The file also includes a pointer to the raw data, but it's needed only to access additional MS2 scans.

By default, it will create a `*.sample5` in the same location as the input file. If you want a different location and name, use the parameter `filename=`

Additional exports are available for features, stats, and MS2 data:

```python
# Save to .sample5
mysample.save()
# Export features as CSV
mysample.export_csv()
# Export features as Excel file
mysample.export_excel()
# Export MS2 spectra to MGF (tons of options available)
mysample.export_mgf()
# Export processing history
mysample.export_history()
# Export acquisition parameters (MS and LC methods)
mysample.export_acquisition()

# more exotic exports, mostly for troubleshooting and testing

# Export DDA stats
mysample.export_dda_stats()
# Export Chromatograms
mysample.export_chrom()
```

## Plotting

### Outputs

All plots will open interactively (in notebook or browser).

If you want to save plots, use `filename="<...>.html"`. In a browser, you can save to PNG using the toolbar.

You might also try to use `filename="<...>.png"` and `filename="<...>.svg"` to directly obtain a bitmap or a vectorized version, but this only works if [additional dependencies](https://docs.bokeh.org/en/2.4.2/docs/user_guide/export.html) are fulfilled.

### Colormaps

Refer to [cmap catalog](https://cmap-docs.readthedocs.io/en/latest/catalog/) for a list of all available colormaps.

### 2D Feature Maps

To visualize raw data and features, we recommend `plot_2d`. It allows to show all the MS1 in an iterative way, overlay features, indicate what features have MS2 or not, and even indicate all MS2 events in the file. More options on scaling, zooming, etc. are encoded. Check the function parameters.

```python
# plot in iterative window (zooming will refresh the rasterized MS1 data)
mysample.plot_2d()
# adjust colormap or marker size.
mysample.plot_2d(markersize=8, cmap='bubblegum')
# create an html. Note that the raster with the MS1 will be static (because only a compressed, resampled, subset is stored)
mysample.plot_2d(filename='myfile.html')
# show all MS2 events
mysample.plot_2d(show_ms2=True)
```

### Feature Statistics

For quality control, use:

```python
mysample.plot_feature_stats()
```

### Plotting Chromatograms

Any Chrom() object is directly plottable with `.plot()`; but we added several plotting functions to facilitate access:

```python
# Plot extracted ion chromatograms for specific features, defined by their UID
mysample.plot_chrom([1, 2, 3])
# Plot total ion chromatogram
mysample.plot_tic()
# Plot base peak chromatogram
mysample.plot_bpc()
```

## Complete Workflow Example

Here's a complete example from loading to export:

```python
import masster

# Load sample
mysample = masster.Sample(filename="data.wiff")

# Process features
mysample.find_features(noise=50, chrom_fwhm=2.0)
mysample.find_adducts()
mysample.find_ms2()

# Visualize
mysample.plot_2d()
mysample.plot_feature_stats()

# Save
mysample.save()

# Export
mysample.export_excel()
mysample.export_mgf()
```

## Next Steps

- See [Tutorial: Identification](Tutorial-Identification) for compound identification workflows
- See [Tutorial: Study Analysis](Tutorial-Study-Analysis) for multi-sample experiments
- See [Visualization](Visualization) for advanced plotting options
