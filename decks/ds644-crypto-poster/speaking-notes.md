# Speaking notes — DS644 poster (A4→A0 panels)

Per-panel presenter notes. Each panel opens by picking up the previous one, so
the talk reads as ONE argument. Plain fact first, then the honest hedge. All
numbers are the frozen/recomputed values in `source_audit.json`.

**Panel 1 — Title.**
"My question is whether a coin's volatility today causally raises its volatility
tomorrow. Short answer up front: there's a strong persistence relationship,
about 0.71 — but I'll be honest about how far the causal reading goes."

**Panel 2 — Question & answer (lead here, 두괄식).**
"Research question first: does own volatility today raise volatility tomorrow,
once I handle endogeneity — common market drivers and the fact that my
volatility measure is noisy? Answer: the persistence coefficient is about 0.71
from 2SLS, 0.705 from fixed effects, and it's stable. The honest scope: it's a
2SLS persistence estimate with an unverified causal interpretation — a placebo
lead-instrument comes out larger, which raises exclusion concerns, so I don't
claim clean causality. Before any of that, let me show you the data and the
regression."

**Panel 3 — Data & setup (the piece that makes the rest followable).**
"Here's the setup in one place. Each observation is one coin on one day — ten
major coins, daily, from 2020 to late 2025, about 21,000 coin-days. It's an
unbalanced panel because Solana lists later. Two separate data feeds: daily
close-to-close returns from Binance daily candles, and a *separate* 5-minute
price series that I use only to build realized variance — the daily candles
can't give me intraday moves, so these really are two distinct inputs. Realized
variance is just how much a coin bounced around that day: chop the day into
5-minute blocks, square each block's return, add them up — bigger means a wilder
day. And the regression itself is simple: next-day log realized variance on
today's own log realized variance, with coin and day fixed effects. Everything
after this is about whether we can trust that one coefficient."

**Panel 4 — Why a naive regression fails.**
"So why can't I just run that regression and call it causal? Two reasons.
Common drivers — persistent market-wide forces move today and tomorrow together,
which is potential confounding. And measurement error — realized variance only
proxies the true volatility. Either one can bias the causal reading, so I need
an instrument: variation in today's volatility that's plausibly unrelated to the
error."

**Panel 5 — The candidate instrument.**
"The rest of the market supplies that variation. The idea: on a turbulent day
the whole market is turbulent, so the other coins' average volatility pushes my
coin's volatility today — that's relevance. The exclusion *hope* is that the
rest of the market only reaches my coin's tomorrow through my coin's today. The
instrument is the log of the plain average raw realized variance of the other
coins that day — average the raw variances first, then take the log. I'm
careful NOT to call it a Bartik or shift-share design: there are no exposure
weights. It's a mechanically-built market average I'm treating as a candidate."

**Panel 6 — First stage.**
"Is that candidate actually relevant? Yes — strongly. And don't be thrown by the
minus sign: a strong instrument only needs to move x predictably, direction
doesn't matter. It's negative for a bookkeeping reason — hold the day's total
volatility roughly fixed, and if the other coins are high, my coin is relatively
low. The strength, F about 80, is what matters, and it's strong. The negative
construction is a reason to be careful about exclusion later, not a sign the
instrument is broken."

**Panel 7 — Headline.**
"Feed that through 2SLS and here's the headline: the persistence coefficient is
about 0.71, and OLS, fixed effects, and 2SLS all land in the same place. I call
it a persistence coefficient, not a demonstrated causal effect."

**Panel 8 — Table 1 (results).**
"Here are the same estimates as a proper table — OLS, fixed effects, 2SLS, a WLS
check, and the over-identification split, each with its coefficient, clustered
standard error, and N. Where the frozen results don't give me a standard error —
fixed effects and the over-ID row — I leave a dash rather than invent one. Note
the first-stage F of 80 and the Sargan p of 0.36 sit right in the table, with
the caveats underneath: clustering on ten coins is approximate, and a
non-significant Sargan is not proof the instrument is valid."

**Panel 9 — Stress test 1: WLS.**
"Now, does the persistence story survive some stress tests? First, weighting:
down-weight the noisiest days with inverse-RV weights. The point estimate barely
moves — 0.68 versus 0.705 — and the standard error roughly doubles. This is a
sensitivity check; the larger SE does not establish any efficiency gain."

**Panel 10 — Stress test 2: big-move probability.**
"Second, ask the same question as a probability. A 'big-move day' is when
tomorrow's return lands in that coin's largest 10% of absolute-return
magnitudes — a per-coin threshold taken from each coin's full return history,
before panel filtering, so this is in-sample association, not forecasting.
Plain probit and logit, with the market term as an included control — not
IV-probit. The average marginal association is about 6.15 percentage points per
log-RV unit — read that as a local slope, not a one-unit jump, and not causal."

**Panel 11 — A separate check: event studies (DiD).**
"Separately from the IV work, a different question on the same volatility
measure: a difference-in-differences around two shocks. I compare treated versus
control log RV around each event. The figure shows a ±60-day window; the DiD
estimates themselves use ±90 days. For the 2024 ETF event the treated group is
BTC and ETH — and only Bitcoin ETFs were approved that day, so ETH is in the
group by construction, not because it was ETF-eligible. This measures event
effects on RV; it does not validate the persistence coefficient."

**Panel 12 — DiD numbers.**
"The ETF effect is positive but imprecise, t about 1.6; the China-ban effect is
essentially zero. The pre-trend slopes in the table are descriptive — log-RV
units per calendar day, compared to an arbitrary 0.005 line, not formal tests. So
I deliberately do NOT say either event 'passes parallel trends'; a market-wide
shock has no clean control group. The ETF estimate is positive but imprecise;
the China-ban estimate is essentially zero — I report both as event effects on
RV, not as a verdict on the persistence estimate."

**Panel 13 — Limitations & provenance.**
"To close honestly: the lead-instrument placebo is larger than the
contemporaneous one, which raises exclusion concerns — it doesn't prove the
instrument invalid, but the causal reading stays unverified. A non-significant
Sargan isn't proof of a valid exclusion, especially since classical Sargan isn't
cluster-robust, and with only ten coins cluster inference is approximate. No
market-beating or first-in-literature claim. The data are daily Binance klines
plus a separate 5-minute realized-variance series, and every number here was
recomputed from the frozen results and logged in the source audit."
