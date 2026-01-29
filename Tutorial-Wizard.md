# Tutorial: Wizard - Automated Processing

The **Wizard** module provides comprehensive automation for mass spectrometry data processing, from raw files to final study results with intelligent parameter testing and batch processing capabilities. The wizard includes automatic polarity detection, eliminating the need to manually specify positive or negative mode.

## Recommended Usage

Run the Wizard with standard settings, to create the analysis scripts in the destination `folder`. The key inputs are the `source` folder that include all MS data (wiff, raw, mzML). Optionally, specify the `polarity` and `num_cores` to speed up samples processing. The key method to generate the scripts is `create_scripts()`, which creates two `*.py` scripts in the destination folder:
* `1_processing.py` for processing samples and assembling the study
* `2_notebook.py` for later interactive analysis of the results (a Marimo notebook script)

## 1. Create Scripts Once

Wizard loads a file and tries to adjust the parameters according to the specific sample. All settings are specified in the `1_processing.py` file. The file can be edited at will to refine the parameters based on prior knowledge or tests. For testing, use `test()` which runs the script for a single file only. Users should verify if they are happy with the results, and then decide whether they want to adapt parameters and test again, or proceed with a full analysis.

```python
from masster import Wizard
wiz = Wizard(source="./raw_data",
                folder="./output",
                num_cores=8)

wiz.create_scripts() # analyze one sample and create *.py scripts
wiz.test() # test sample processing with one sample
```

## 2. Iteratively Test and Adapt

At this point, check in `folder` whether the results generated for the first file are ok and complete. If not, you might want to edit `1_processing.py` and test again. You'll find more details on the key parameters below. Iterate until happy.

### Key Parameters to Modify in 1_processing.py

#### Sample processing

| Parameter | Typical Values | When to Adjust |
|-----------|----------------|----------------|
| `noise` | 50 (TOF), 1e5 (Orbitrap) | Poor peak detection |
| `chrom_fwhm` | 0.5-5.0 seconds | Peak width in seconds (FWHM). Use 0.5 for 2 min gradients, and 2.0 for long gradients. |
| `chrom_peak_snr` | 5-10 | Too many noisy peaks. Note that these are filtered also later at the study level. |

#### Study-level

| Parameter | Typical Values | When to Adjust |
|-----------|----------------|----------------|
| `min_samples_per_feature` | 2-20 | Feature filtering, indicates how many times a feature must be detected across files to be retained |
| `rt_tol` | 1.0-5.0 seconds | Alignment issues |
| `mz_tol` | 0.01-0.05 Da | Mass accuracy problems |

#### Most common fixes

- **No peaks detected**: Lower `noise` or `chrom_peak_snr`
- **Too many peaks**: Raise `noise` or `chrom_peak_snr`
- **Wrong peak shapes**: Adjust `chrom_fwhm` to match your chromatography
- **Poor alignment**: Increase `rt_tol` for broader RT tolerance

## 3. Run Full Analysis

Once the single file processing is ok, run the full analysis in the same Python session with:

```python
result = wiz.run()
```

### Alternative Command Line Options

#### Option 1: Run the generated workflow script

If you want to run from a command line, open a terminal window, move to the environment with masster (see installation), and type

```bash
uv run python "<path-to-folder>\1_processing.py"
```

Execution will take long, depending on the number of samples, size, and `num_cores`.

#### Option 2: Run everything in one command

Alternatively, you can create scripts and run the full workflow directly from the command line without entering a Python session:

```bash
uv run python -c "from masster import Wizard; wiz = Wizard(source='D:/Data/studies/my_study/raw', folder='D:/Data/studies/my_study/masster'); wiz.create_scripts(); wiz.test_and_run()"
```

This one-liner approach:
- Creates the Wizard instance with your source and output folders
- Generates the analysis scripts (`create_scripts()`)
- Tests with a single file and then runs the full batch (`test_and_run()`)
- Is useful for automation, batch processing, or when you want everything in one command

**Note**: Replace `'D:/Data/studies/my_study/raw'` and `'D:/Data/studies/my_study/masster'` with your actual source and output folder paths. Use forward slashes `/` even on Windows for compatibility.

## 4. Output Files

The Wizard generates different output files depending on the method used:

### create_scripts() Output

- **`1_processing.py`** - Complete sample processing + study assembly script
- **`2_notebook.py`** - Marimo notebook script for interactive analysis

### run() Output (after running workflow)

- **Script files** (must already exist)
- **`sample_name.sample5`** - Individual processed sample files
- **Processing logs** with detailed progress information

### After Running 1_processing.py

The workflow script processes raw files and creates:
- **Sample5 files**: One `.sample5` file per input raw file
- **Processing logs**: Detailed progress and error information
- **Resume capability**: Can restart from interruptions

## 5. Next Steps

You can either use the exported results (e.g. xlsx) or revise the analysis interactively in a notebook. For the latter, we provide a template script that can be extended at will:

```bash
# Run interactive analysis
uv run marimo edit "<path-to-folder>\2_notebook.py"
```

The notebook provides:
- **Study Loading**: Automatic detection of processed samples
- **Study Information**: Summary statistics and metadata
- **Interactive Interface**: Web-based exploration environment
- **Extensible**: Easy to add custom analysis and visualizations

## Methods Summary

| Method | Single File Test | Full Batch | Best For |
|--------|------------------|------------|----------|
| `test_only()` | ✅ Yes | ❌ No | Parameter validation, debugging |
| `test_and_run()` | ✅ Yes | ✅ Yes (automatic) | One-step processing with validation |
| `run()` | ❌ No | ✅ Yes | Direct full batch processing |

## Next Steps

- See [Tutorial: Sample Analysis](Tutorial-Sample-Analysis) for detailed sample processing
- See [Tutorial: Study Analysis](Tutorial-Study-Analysis) for multi-sample experiments
- See [Tutorial: Identification](Tutorial-Identification) for compound identification
