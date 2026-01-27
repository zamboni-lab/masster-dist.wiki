# Tutorial: Interpret Results (`study.xlsx`, `consensus.csv`, `consensus.mgf`)

This tutorial is for people who **receive** MASSter outputs (e.g. from the Wizard), and want to interpret results without re-running processing.

## What you typically get

- `study.xlsx` (main workbook)
- `consensus.csv` (tabular export of consensus features)
- `consensus.mgf` (MS2 spectra for identification tools)
- `1_processing.py` (the processing recipe that generated the results)
- `2_notebook.py` (interactive analysis starter)

## First: `_uid` vs `_id`

If you’re confused by identifiers, read [Core Concepts](Concepts) first.

Rule of thumb:
- use `*_uid` for stable cross-referencing and exports,
- use `*_id` for quick interactive work inside one session.

## The key sheets in `study.xlsx`

Most workflows can be understood from these sheets:

1. `samples` — one row per sample (metadata, file path, QC labels, etc.)
2. `consensus` — one row per aligned/merged feature (the “main table”)
3. `identification` — detailed annotation matches (if identification ran)
4. `gaps` — detection presence/absence matrix
5. `matrix` — quantitative matrix (default: chromatographic area per sample)

## Practical checks you should do first

- Are all expected samples present? (sheet: `samples`)
- Do QCs/blanks look reasonable? (e.g. number of features, drift vs injection order)
- Are there obvious outliers? (few features, abnormal intensity totals)

## Using `consensus.csv` vs `consensus.mgf`

- `consensus.csv`: best for filtering, statistics, and joining external annotations back.
- `consensus.mgf`: best for MS2 identification tools; keep `*_uid` fields for robust linking.

