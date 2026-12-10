## Submission summary

This update adds two executable HTML vignettes covering prediction from a
single degradation signal with a fixed failure threshold and prediction from
multiple sensors using a health index. Both use data included in the package.
The help pages for `predict_rul()` and `prul()` also clarify their outputs.

## Local validation

- Debian GNU/Linux 13 (x86_64), R 4.6.2.
- `R CMD build .` produced `degradr_1.0.3.tar.gz` with both HTML vignettes.
- `R CMD check --as-cran degradr_1.0.3.tar.gz` completed with 0 errors,
  0 warnings, and 0 notes. It ran the examples and tests, rebuilt both
  vignette outputs, and checked the HTML and PDF manuals.
