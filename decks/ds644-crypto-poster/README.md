# DS644 — "Does Volatility Cause Volatility?" (A4→A0 poster)

Copied PDF snapshot of the DS644 Advanced Econometrics term-project poster,
following the copied-course-deck convention used for `eprop` and `timeseries`.
The editable source-of-truth lives in the course repo.

- [A4 panels PDF](panels.pdf): 13 A4-landscape panels; print at 100% and tile
  4×4 onto one A0 board (13 panels, last 3 cells blank; see [print & mount](print_and_mount.md)).
- [Editable PowerPoint](panels.pptx) — the editable master.
- [Archive LaTeX](slides.tex) and [its PDF](slides.pdf).
- [A0 assembled preview](a0_preview.png).
- [Poster text](poster_text.md) and [speaking notes](speaking-notes.md).
- [Source audit](source_audit.json): recomputed frozen numbers, instrument
  definition, data inputs, and the honest-framing corrections.

## What it shows

A **candidate leave-one-out market instrument** for next-day volatility
persistence on 10 crypto coins (daily, 2020-01-01 to 2025-10-29, N = 20,961).
Persistence coefficient **β ≈ 0.71** (2SLS; ≈ 0.705 FE/OLS), presented as a
2SLS persistence estimate with an **unverified causal interpretation** — the
first stage is strong but negative, and a placebo lead-instrument is larger,
which raises exclusion concerns. Discrete choice (included-control probit/logit,
average marginal association ≈ 6.15 pp per log-RV unit, a local derivative), a
WLS sensitivity check, and a DiD credibility contrast (descriptive pre-trends;
no "passes parallel trends" claim) round out the course-method coverage.

Not a Bartik/shift-share design (no exposure weights); no market-beating or
first-in-literature claim. Numbers were recomputed against the frozen analysis
results and gated by a verifier.

## Source of truth

Editable source, figure/estimator pipeline, frozen results, and the verifier
live in the course repo:
`ChorokLeeDev/advanced-econometrics-2026` →
`projects/ds644-crypto-volatility/` (deck in
`deliverables/2026-12-08_a4-panels-a0/`, analysis in `analysis/`).

Refresh this snapshot from that folder when the deck changes. Local source
paths and SHA-256 hashes of every copied file are in
[copy-manifest.json](copy-manifest.json).
