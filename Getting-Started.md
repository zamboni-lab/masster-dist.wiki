# Getting Started

## Quick Start with Wizard

The fastest way to process your LC-MS/MS data is using the Wizard, which automates the entire workflow from raw files to final results.

### Basic Wizard Usage

Activate environment in which you installed MASSter. We warmly recommend using `uv` 
Start a Python session, or create a *.py and edit it with e.g. Visual Studio Code, and execute the following code:

```python
from masster import Wizard

wiz = Wizard(
    source=r'C:\data\raw_files',       # Folder with RAW/WIFF/mzML/.d files
    folder=r'C:\data\results',         # Output folder
    polarity='positive',               # Or 'negative' > OPTIONAL
    num_cores=8                        # Number of CPU cores to use > OPTIONAL
)

wiz.test_and_run()
```
The last row determines the action. The options are `.create_scripts()`, `.run()`, `.test_and_run()`. More below. 

In a terminal window, once the environment is activated, you can also type everything in a single line. In this example, we omit just specifiy the source and destination folders.
```bash
uv run python -c "from masster import Wizard; wiz = Wizard(source=r'C:\data\raw_files', folder=r'C:\data\results'); wiz.create_scripts()"
# or
python -c "from masster import Wizard; wiz = Wizard(source=r'C:\data\raw_files', folder=r'C:\data\results'); wiz.create_scripts()"
```

That's it! With `.run()`, the wizard will:

1. Discover all MS files in the source folder, including subfolders.
2. Open one file, study it, and derive "ideal" settings.
3. Process each sample (feature detection, MS2 assignment, ...)
4. Assemble all samples into a study
5. Align retention times across samples
6. Merge features into a unique, possibly large matrix
7. Fill missing values through data recursion.
8. Generate visualizations
9. Export results in multiple formats

Once done, all resulting files will be stored in the `folder`. Importantly, in there you'll find two scripts. 
- `1_processing.py` is the code that was used to perform the analysis (i.e. steps 1-9). You can open, edit, add and remove at will. Once happy, you can rerun the script to update the automatic analysis. Notice that the script has a resume=True function, and will skip a file if the results are already present as a `*.sample5` file. Set resume to False or delete all `sample5` files to restart from scratch
- `2_notebook.py` is a Marimo notebook, which is prepared with blocks to perform common data analyis step. It has placeholders for the annotation (by MS1, MS2, or...) and should be adapted based on the study needs. Users should modify at will, and save it to obatain a fully reproducible data analysis.

This is just an illustration of the basic, automated operation

## Processing Individual Samples

The processing of single samples pivots around the `Sample` class. Any of these functions can be added to the above script to customize the analysis.

### Loading a Sample

```python
from masster import Sample

# Load from various formats
sample = Sample(filename="experiment.mzML")    # Or mz5
# or
sample = Sample(filename="experiment.raw")     # Thermo (Windows, requires rawreader)
# or
sample = Sample(filename="experiment.wiff")    # SCIEX (Windows, requires rawreader)
```
We recommend to use raw data, or mzML/mz5 in profile format. In the public version, data from other vendors must be converted to mzML/mz5 using Pwiz.

### Feature Detection

```python
# Detect features (peaks) in the sample
sample.find_features()

# Find MS2 spectra for detected features
sample.find_ms2()

# Find adducts and isotopes
sample.find_adducts()
sample.find_iso()
```

### Visualization

```python
# Create 2D feature map
sample.plot_2d()

# Plot DDA statistics
sample.plot_dda_stats()

# Extract and plot specific chromatogram
eic = sample.get_eic(mz=150.065, mz_tolerance=0.01)
eic.plot()
```

### Export Results

```python
# Export feature table
sample.save()
sample.export_excel()
sample.export_mgf("spectra.mgf")
```

## Working with Studies

For multi-sample experiments, use the Study class.

### Creating a Study

```python
from masster import Study

# Initialize study with folder
study = Study(folder=r"C:\data\study")

# Load samples from folder (supports wildcards)
study.add(r"C:\data\samples\*.mzML")
# or add individual samples
# study.add_sample("sample1.mzML", name="S1")
```

### Processing Workflow

```python
# Align retention times
study.align()

# Merge features across samples
study.merge()

# Fill missing values
study.fill()

# Identify features
study.identify(lib="library.json")
```

### Analysis and Visualization

The study dashboard offers the quickest way of peeking into the results:
```python
study.dashboard()
```
It will open a browser with an interactive user interface that does not require any coding/scripting knowledge:

![dashboard](https://github.com/zamboni-lab/masster-dist/wiki/pics/dashboard.png)

The dashboard is designed to be easy to use, and provide a set of generic views and plots. The options are limited. Expert users, and scripts, can produce tailored plots (in html, png, ... format) using the embedded plot functions:

```python
# Principal Component Analysis
study.plot_samples_pca()

# Heatmap
study.plot_heatmap()

# Volcano plot (requires differential analysis setup)
study.plot_volcano(samples1=[0, 1, 2], samples2=[3, 4, 5])
```

### Export Study Results

```python
# Export to CSV
study.export_csv("results.csv")

# Export to Excel with multiple sheets
study.export_excel("results.xlsx")

# Export to mzTab format
study.export_mztab("results.mztab")
```

## Working with Spectra

The Spectrum class provides tools for individual spectrum processing.

### Creating Spectra

```python
import numpy as np
from masster import Spectrum

# Create from arrays
mz = np.array([100.05, 150.10, 200.15])
intensity = np.array([1000, 5000, 3000])

spectrum = Spectrum(mz=mz, inty=intensity, ms_level=1)
```

### Spectrum Operations

```python
# Check if centroided
is_centroided = spectrum.check_if_centroided()

# Trim m/z range
spectrum.mz_trim(min_mz=100, max_mz=1000)

# Keep top N peaks
spectrum.keep_top(n=50)

# Scale intensities
spectrum.scale(method='max')

# Plot
spectrum.plot()
```

## Working with Chromatograms

The Chromatogram class handles retention time profiles.

### Creating Chromatograms

```python
import numpy as np
from masster import Chromatogram

# Create retention time and intensity arrays
rt = np.linspace(0, 300, 1000)  # 5 minutes
intensity = np.random.normal(1000, 100, 1000)

chrom = Chromatogram(rt=rt, inty=intensity, label="TIC")
```

### Chromatogram Operations

```python
# Find peaks
peaks = chrom.find_peaks()

# Integrate chromatogram
integrated = chrom.integrate()

# Get peak area
if peaks:
    area = chrom.get_area()

# Plot
chrom.plot()
```

## Common Workflows

### Complete Sample Analysis

```python
from masster import Sample

# Load sample
sample = Sample(filename="sample.mzML")

# Process
sample.find_features()
sample.find_ms2()
sample.find_adducts()

# Identify
sample.lib_load("library.json")
sample.identify()

# Visualize
sample.plot_2d()
sample.plot_dda_stats()

# Export
sample.export_features("results.xlsx")
sample.export_mgf("ms2_spectra.mgf")
```

### Complete Study Analysis

```python
from masster import Study

# Create and load study
study = Study()
study.add("samples/*.mzML")

# Process
study.align()
study.merge()
study.fill()

# Identify
study.identify(lib="library.json")

# Visualize
study.plot_samples_pca()
study.plot_heatmap()

# Export
study.export_excel("results.xlsx")
study.export_csv("results.csv")
```

## Tips and Best Practices

1. **Use Wizard for batch processing** - It handles everything automatically
2. **Process in profile mode** - Let masster handle centroiding for best results
3. **Use multiple cores** - Set `num_cores` for parallel processing
4. **Save intermediate results** - Use `.save()` to cache processed samples
5. **Monitor memory usage** - For large datasets, process in batches
6. **Check data quality** - Use `plot_dda_stats()` to assess run quality

## Next Steps

- See the [Tutorial: Wizard](Tutorial-Wizard) for automated processing
- See the [Tutorial: Sample Analysis](Tutorial-Sample-Analysis) for detailed sample processing
- See the [Tutorial: Study Analysis](Tutorial-Study-Analysis) for multi-sample experiments
- See the [Tutorial: Identification](Tutorial-Identification) for compound identification
