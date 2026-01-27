# Optional: `massterissimo`

`massterissimo` is an optional companion package that hosts features that are not part of the base `masster` install.

Install:

```bash
pip install massterissimo
```

## What moves into `massterissimo` (by design)

Some functionality is implemented in `massterissimo` so:

- the base `masster` install stays smaller, and
- optional heavy dependencies stay optional.

Examples include:

- `Study.analyze_umap()` (UMAP + clustering analysis)
- `identify2()` (MS1+MS2 identification workflow)
- `export_mgf_batch()` (batch MGF export helpers)

If you call one of these methods without `massterissimo`, MASSter raises an `ImportError` telling you to install it.

