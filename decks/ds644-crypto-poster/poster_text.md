# Poster text — DS644 A4→A0 panels (research content)

Research content only; printing mechanics are in `print_and_mount.md`. 13 panels,
conclusion-first, framed as one argument (IV spine → results table → three stress
tests → limitations). Numbers are the frozen/recomputed values in
`source_audit.json`.

---

**1 — Title.** Does Volatility Cause Volatility? A leave-one-out market
instrument for next-day volatility persistence in crypto. DS644 · Student
20253974 · 10 coins · daily · 2020-01-01 to 2025-10-29 · N = 20,961 coin-days.

**2 — Research question & answer (두괄식).** Question: does a coin's own
volatility today raise its volatility tomorrow once endogeneity (common drivers +
measurement error) is handled? Answer: persistence coefficient β ≈ 0.71 (2SLS);
≈ 0.705 (FE/OLS), from a candidate leave-one-out market instrument in a two-way
fixed-effects panel. Scope: a 2SLS persistence estimate with **unverified causal
interpretation** — the lead-instrument result (1.46 > 0.71) raises exclusion
concerns.  → *First, the data and the regression.*

**3 — Data & setup.** One observation = one coin on one day. 10 coins, daily,
2020-01-01 to 2025-10-29, N = 20,961 coin-days (unbalanced; SOL lists later). Two
distinct feeds: (1) daily returns from Binance daily candles; (2) a separately
imported daily RV series, computed from 5-min returns (daily candles do not
supply the intraday moves RV needs). RV = each day's 5-min returns squared and
summed ("how much it bounced"). Regression: next-day log RV (y) on today's own
log RV (x), coin FE + day FE.  → *A plain regression of y on x can mislead the
causal interpretation.*

**4 — Why a naive regression fails.** Can mislead the causal reading via common
drivers (potential confounding) and measurement error (RV is a noisy proxy).
Either **can** bias it → need an instrument.  → *The rest of the market supplies
that variation.*

**5 — Candidate leave-one-out instrument.** Idea: on turbulent days the whole
market is turbulent, so the others' average volatility moves my coin's volatility
today (relevance); the exclusion *hope* is it reaches tomorrow only through today.
z_it = log[(1/(n_t−1)) · Σ_(j≠i) RV_jt], n_t = number of coins with data that day;
y_it = β·x_it + α_i + δ_t + ε_it. **Not a Bartik/shift-share design** (no exposure
weights).  → *Is it relevant? First stage.*

**6 — First stage.** Don't be thrown by the minus sign: a strong instrument only
needs to move x predictably. Negative for a bookkeeping reason (π ≈ −4.65, corr
≈ −0.82); strength F ≈ 80 ≫ 10. Construction/exclusion concern, not a proved
collapse.  → *Feed through 2SLS → headline.*

**7 — Headline (figure).** 2SLS β ≈ 0.708 (SE 0.010); FE ≈ 0.705; OLS ≈ 0.705 —
stable. β is a persistence coefficient, not a demonstrated causal effect.
→ *The same result as a table.*

**8 — Table 1 (persistence estimates).** Dependent var = next-day log RV.
OLS on FE residuals 0.7052 (SE 0.0100, N 20,961, reproduces within-FE β);
FE 0.7052 (SE —); 2SLS 0.7078 (SE 0.0100, first-stage F 80.0, π −4.65); WLS
0.6818 (SE 0.0211); over-ID 0.7095 (Sargan p 0.357, N 20,951). SEs clustered by
coin (~10 → approximate); FE/over-ID SEs not in frozen set → "—"; over-ID split
instruments average LOG RV within cap groups on the smaller lead-available
sample.  → *Does it hold up under alternative treatments?*

**9 — Robustness: WLS.** Inverse-RV weighting → β ≈ 0.682 (SE 0.021) vs OLS
0.705 (SE 0.010); SE ratio ≈ 2.10. A sensitivity check; the SE increased here,
which does not establish FGLS efficiency.  → *Ask it as a probability.*

**10 — Robustness: big-move probability.** "Big-move day" = tomorrow's |return|
in that coin's largest 10% of absolute-return magnitudes (threshold from each
coin's full OHLCV return history, before panel filtering → in-sample). Probit x
0.3914 (base 0.099, AME 0.0615 /log-RV unit); logit x 0.7364. Plain probit/logit
with the market term as an **included control** (not IV-probit); AME is an average
**local slope**, not a finite jump, not causal.  → *Separately, do event studies
move RV?*

**11 — A separate check: event studies (DiD, figure).** A separate event-based
comparison on the same volatility measure: treated−control gap in log RV around
two shocks. Figure window ±60 calendar days; DiD estimates use ±90 calendar days;
group dummy + day dummies, no coin dummies. ETF event treated = BTC, ETH only
(only Bitcoin ETFs approved 2024-01-10; ETH treated by construction, not
ETF-eligible then).  → *What the events show.*

**12 — DiD numbers.** Spot-ETF +0.2081 (t 1.60, N 1,810, pre-trend −0.0019);
China ban −0.0145 (t −0.072, N 1,770, pre-trend +0.0053). Pre-trend slopes are
**descriptive** (log-RV units per calendar day) vs an arbitrary 0.005 cutoff —
not tests. No "passes parallel trends" claim. The ETF estimate is positive but
imprecise; the China-ban estimate is essentially zero — reported as event effects
on RV, not a verdict on β.  → *What we can and cannot conclude.*

**13 — Limitations & provenance.** Exclusion concerns, not proven invalidity:
lead-instrument β ≈ 1.46 > 0.71 → causal interpretation unverified; split β
≈ 0.710, Sargan p ≈ 0.357 (non-rejection ≠ exclusion validation, not
cluster-robust). Few coins (~10) → approximate cluster inference. No
market-beating or first-in-literature claim. Data: daily returns from Binance
daily klines + a separately-imported 5-min realized-variance series (daily
candles do not supply intraday returns), 10 coins, 2020-01-01 to 2025-10-29
(N=20,961). Panel SHA-256 f5a81ec0…f0ca; numbers recomputed in
`source_audit.json`; discrete-choice framing verified against Lecture 9. Refs:
Andersen & Bollerslev (1998); Goldsmith-Pinkham, Sorkin & Swift (2020).
