# Tutorial: Study Analysis

Goal: process **many samples** into a single aligned/merged dataset (consensus features), then export results.

Prerequisites:
- Read [Core Concepts](Concepts) once.

## 1) Create a `Study` and load samples

```python
import masster

study = masster.Study(folder="results")
study.load("data/*.sample5")  # recommended input for studies
study.info()
```

If you only have raw files, you can still load them, but for large studies `.sample5` is strongly recommended.

## 2) Process samples (feature detection + MS2 linking)

```python
study.process()
```

Common pattern: filter low-quality features before alignment.

```python
study.features_filter(chrom_coherence_min=0.5)
```

## 3) Align across samples

```python
study.align()
study.plot_alignment()
```

For large datasets, consider the KD-tree method if you’ve validated it for your instrument/gradient.

## 4) Merge into consensus features

```python
study.merge()
study.consensus_df
```

## 5) (Optional) Gap filling

```python
study.fill_chrom()
```

## 6) Export results

```python
study.export_excel()     # study.xlsx (main artifact)
study.export_csv()       # consensus.csv
study.export_mgf()       # consensus.mgf
study.export_history()   # processing audit trail
```

Next:
- Learn how to interpret the outputs: [Tutorial: Interpret Results](Tutorial-Interpret-Results)
- If you want a reproducible “one-button” pipeline with scripts: [Tutorial: Wizard Pipeline](Tutorial-Wizard)

