# Poster text — DS644 A4→A0 panels (research content)

Research content only; printing mechanics are in `print_and_mount.md`. 11 panels,
conclusion-first. Numbers are the frozen/recomputed values in `source_audit.json`.

---

**1 — Title.** Does Volatility Cause Volatility? A leave-one-out market
instrument for next-day volatility persistence in crypto. DS644 · Student
20253974 · 10 coins · daily · 2020-01-01 to 2025-10-29 · N = 20,961.

**2 — Research question & answer (두괄식).**
Question: does a coin's own volatility today raise its volatility tomorrow once
endogeneity (common drivers + measurement error) is handled? Answer: persistence
coefficient β ≈ 0.71 (2SLS); ≈ 0.705 (FE/OLS), from a candidate leave-one-out
market instrument in a two-way fixed-effects panel. Scope: a 2SLS persistence
estimate with **unverified causal interpretation** — the lead-instrument result
(1.46 > 0.71) raises exclusion concerns; the causal reading remains unverified.

**3 — Why a naive regression fails.** The causal reading can be biased by common
drivers (persistent market-wide forces move today and tomorrow together —
potential confounding) and by measurement error (RV is a noisy proxy). Either
**can** bias it. x_it = log RV_it (own-volatility regressor); y_it = next-day log
RV.

**4 — Candidate leave-one-out instrument.**
RV = daily 5-minute realized variance (sum of squared 5-min log returns).
z_it = log[(1/(n_t−1)) · Σ_(j≠i) RV_jt]; y_it = β·x_it + α_i + δ_t + ε_it.
n_t varies (unbalanced). **Not a Bartik/shift-share design** — no heterogeneous
exposure weights; a mechanically-constructed market average used as a candidate
instrument.

**5 — First stage.** Strong but **negative** within relation: π ≈ −4.65,
residualized corr ≈ −0.82, cluster t² ≈ 80 (F ≈ 80), R² ≈ 0.67. Mechanical:
given the daily sum, z decreases in own x. A construction/exclusion concern, not
a proved algebraic collapse (nonlinear log; day FE do not force collinearity).

**6 — Headline.** β ≈ 0.708 (2SLS, SE 0.010); FE ≈ 0.705; OLS ≈ 0.705. Stable.
β is a persistence coefficient, not a demonstrated causal effect.

**7 — WLS sensitivity (Lecture 4).** Inverse-RV weighting after unweighted
demeaning → β ≈ 0.682 (SE 0.021) vs OLS 0.705 (SE 0.010); SE ratio ≈ 2.10. A
sensitivity check; the SE increased here, which does not establish FGLS
efficiency.

**8 — Discrete choice (Lecture 9).** Large move = next-day |return| above that
coin's own top-decile |return| (per-coin 90th percentile). Plain probit/logit
with C(coin) and the leave-one-out market term as an **included control** (not
IV-probit). Average marginal association ≈ 6.15 pp per log-RV unit (base ≈ 9.9%;
probit x 0.391; logit x 0.736; AME 0.0615). A **local slope** (average
derivative), not a finite +1-unit jump and not an identified causal effect;
in-sample association.

**9 — DiD event study (Lecture 8).** Treated−control weekly gap in log RV.
Figure window ±60 calendar days; DiD estimates use ±90 calendar days; group
dummy + day dummies, no coin dummies. ETF event treated = BTC, ETH only (only
Bitcoin ETFs approved 2024-01-10; ETH treated by construction, not ETF-eligible
then).

**10 — DiD numbers.** Spot-ETF: DiD +0.208, t 1.60, N 1,810, pre-trend slope
−0.0019. China ban: DiD −0.0145, t −0.072, N 1,770, pre-trend slope +0.0053.
Pre-trend slopes are **descriptive** (log-RV units per calendar day) vs an
arbitrary 0.005 cutoff — not tests. No "passes parallel trends" claim.

**11 — Limitations & provenance.** Exclusion concerns, not proven invalidity:
the lead-instrument result (β ≈ 1.46 > 0.71) raises exclusion concerns; causal
interpretation remains unverified. Split-instrument β ≈ 0.710, Sargan p ≈ 0.357
— non-rejection is not exclusion validation, classical Sargan not cluster-robust.
Few coins (~10) → approximate cluster inference. No market-beating or
first-in-literature claim. Data: daily returns from Binance daily klines, plus a
separately-imported 5-min realized-variance series (daily candles do not supply
intraday returns), 10 coins, 2020-01-01 to 2025-10-29 (N=20,961). Panel SHA-256
f5a81ec0…f0ca;
numbers recomputed in `source_audit.json`; discrete-choice framing verified
against Lecture 9. Refs: Andersen & Bollerslev (1998); Goldsmith-Pinkham, Sorkin
& Swift (2020).
