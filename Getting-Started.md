# Getting Started

This page is the shortest path from “I have raw LC–MS data” to “I have results I can interpret”.

## 1) Install

Recommended: use a fresh Python environment.

```bash
pip install masster
```

Optional but recommended (vendor raw access):

```bash
pip install rawreader
```

Optional extensions (identification + some advanced analytics):

```bash
pip install massterissimo
```

## 2) Choose your workflow

Pick the path that matches your goal:

- **One file** (exploration / method dev): follow [Tutorial: Sample Analysis](Tutorial-Sample-Analysis)
- **Many files** (study / cohort): follow [Tutorial: Study Analysis](Tutorial-Study-Analysis)
- **Reproducible pipeline** (recommended for real projects): follow [Tutorial: Wizard Pipeline](Tutorial-Wizard)

## 3) What you should read once (to avoid confusion later)

- [Core Concepts](Concepts): `_id` vs `_uid`, `Sample` vs `Study`, file formats (`.sample5`, `.study5`)
- [Tutorial: Interpret Results](Tutorial-Interpret-Results): what the exported tables mean

