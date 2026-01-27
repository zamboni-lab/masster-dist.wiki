# Reference: `study.xlsx`

This page summarizes how to read the MASSter Excel export (`study.xlsx`), without duplicating the full column-by-column reference.

For a guided workflow, see: [Tutorial: Interpret Results](Tutorial-Interpret-Results).

## `samples` (one row per sample)

Use this sheet to validate experimental design and QC:
- check all expected samples exist,
- check `sample_type` (QC/Blank/Sample/Standard) and injection order,
- flag samples with unexpectedly low `num_features`.

## `consensus` (one row per consensus feature)

This is the “main table”.

Common high-level columns (names may vary slightly by version/pipeline):
- feature identity: `consensus_id`, `consensus_uid`, `mz`, `rt`
- abundance summaries: `inty_mean`, `chrom_area_mean`, …
- quality summaries: `quality`, chromatographic coherence/prominence summaries
- MS2 summaries: number of linked MS2 spectra / energies
- identification summaries (if present): `id_top_*`, `id_source`

## `identification` (detailed matches)

This is usually “one row per feature–match”.

Typical columns:
- feature linkage: `consensus_uid` (or `feature_uid`)
- match metadata: compound name, formula, adduct, InChIKey (if available)
- match quality: `mz_delta`, `rt_delta` (if applicable), `score`, `matcher`

## `gaps` (presence / absence)

Matrix with values like:
- `1` = detected
- `0` = missing

Use this to understand coverage and missingness patterns.

## `matrix` (quantification)

Quantitative matrix (default often chromatographic area).

Typical downstream steps:
- filter features (missingness, QC behavior, annotation),
- log-transform and normalize,
- run PCA/UMAP/clustering/statistics (inside or outside MASSter).

