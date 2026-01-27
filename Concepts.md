# Core Concepts

This page collects *shared concepts* so the tutorials don’t repeat the same explanations.

## Objects: `Sample` vs `Study`

- `Sample`: one raw LC–MS(/MS) file. Output is a feature table (`features_df`) and linked MS2 spectra.
- `Study`: multiple samples. Output is a consensus feature table (`consensus_df`) plus sample metadata (`samples_df`) and (optionally) gap-filled matrices.

## Identifiers: `_id` vs `_uid`

You’ll see both numeric and UUID identifiers:

- `*_id` (integer): fast internal index, can change after filtering/reprocessing.
- `*_uid` (UUID string): stable cross-session identifier (best for exports and cross-referencing).

MGF exports typically include both, to support fast lookup and stable linking.

## Tables / dataframes you’ll use often

- `features_df` (Sample): one row per detected feature.
- `samples_df` (Study): one row per sample + metadata used for plots.
- `consensus_df` (Study): one row per aligned/merged (consensus) feature.
- `id_df` (Sample/Study): identification matches (if identification was run).

## File formats

- Raw formats: `.wiff/.wiff2`, `.raw`, `.d`, `.mzML` (availability depends on vendor/open format).
- MASSter persistent formats:
  - `.sample5`: an analyzed `Sample` saved for fast reload.
  - `.study5`: a processed `Study` saved for fast reload and sharing.

## Parameters + history

MASSter methods have many parameters; most users should keep defaults and only tune a few “big levers”.

Useful introspection:

```python
sample.info()
sample.history
sample.parameters
```

In `Study`, `samples_df` is the central place for sample annotations (group/batch/type) and for consistent plot colors.

