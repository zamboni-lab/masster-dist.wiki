# Visualization

This page collects visualization conventions so tutorials can link here instead of repeating plotting notes.

## 1) Output formats

Most interactive plots can be:
- shown inline (notebook) or opened in a browser, and/or
- saved via `filename=...`:
  - `.html` for interactive output
  - `.png` for a bitmap image
  - `.svg` for a vector graphic

## 2) Colormaps

MASSter plots use the `cmap` library (large palette catalog).

Rule of thumb:
- pick any palette name,
- add `_r` to reverse it (e.g. `bubblegum` → `bubblegum_r`).

## 3) Consistent sample colors in `Study`

Many study plots reuse colors stored in `study.samples_df` so the same sample stays the same color across plots.

```python
study.set_sample_color()  # sequential default palette
study.set_sample_color(by="sample_type", palette="Set1")
study.set_sample_color(by="sample_group", palette="Tab10")
```

## 4) Useful “first plots”

Sample:
```python
sample.plot_2d()
sample.plot_feature_stats()
```

Study:
```python
study.plot_alignment()
study.plot_consensus()
study.plot_pca()
```

