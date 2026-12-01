# Speaking notes — DS644 poster (A4→A0 panels)

Short presenter notes, one block per panel. Plain language; lead with the
answer. All numbers are the frozen/recomputed values (see `source_audit.json`).
Keep the honest hedges — do not upgrade them to causal claims when speaking.

**Panel 1 — Title.**
"My question is whether a coin's volatility today causally raises its volatility
tomorrow. Short version of the answer: there is a strong persistence
relationship, about 0.71, but I'll be honest about how far I can push the causal
reading."

**Panel 2 — Question & answer (lead here).**
"Research question first: does own volatility today raise volatility tomorrow,
once I deal with common market drivers and the fact that realized variance is a
noisy measure? Answer: the persistence coefficient is about 0.71 from 2SLS,
0.705 from fixed effects — stable. But I call it a persistence estimate with an
unverified causal interpretation: a placebo lead-instrument is actually larger,
which raises exclusion concerns, so the causal reading stays unverified."

**Panel 3 — Why OLS fails.**
"Two reasons the causal reading can be biased. Common drivers: persistent
market-wide forces move today and tomorrow together — potential confounding.
Measurement error: realized variance only proxies true volatility. Either one
*can* bias the causal interpretation, so I look for an instrument."

**Panel 4 — The candidate instrument.**
"RV here is daily 5-minute realized variance. I use the log of the average raw
RV of the *other* coins that day — a leave-one-out market measure. I'm careful
NOT to call it a Bartik or shift-share design: there are no exposure weights.
It's a mechanically constructed market average that I'm treating as a candidate
instrument."

**Panel 5 — First stage.**
"The first stage is strong — F about 80 — but notice it's NEGATIVE. That's
mechanical: once you hold the daily total fixed, a coin's own value and the
leave-one-out average of the rest move in opposite directions. So relevance is
not in doubt, but the construction itself is a reason to be cautious about
exclusion. I do not claim the day fixed effects make it collapse algebraically —
the log form is nonlinear."

**Panel 6 — Headline.**
"Across OLS, fixed effects, and 2SLS the persistence coefficient sits around
0.705–0.708. I call it a persistence coefficient, not a demonstrated causal
effect."

**Panel 7 — WLS.**
"Inverse-RV weighting is a sensitivity check. The point estimate barely moves
(0.68) and the standard error roughly doubles. The SE increased here — that does
not establish FGLS efficiency; I present it only as a robustness check."

**Panel 8 — Discrete choice.**
"A large move is a next-day absolute return above that coin's own top-decile
return — a per-coin 90th-percentile threshold. Plain probit and logit for that
probability, with coin indicators and the market term as an included control —
this is NOT IV-probit. The average marginal association is about 6.15 percentage
points per log-RV unit. Read that as a local slope, an average derivative — not
a full one-unit jump, and not an identified causal effect. And the thresholds
were set over the whole history, so it's in-sample association, not forecasting."

**Panel 9 — DiD event study.**
"Here's the identification-discipline part. I plot the treated-minus-control
weekly gap in log RV. The figure shows a ±60 calendar-day window; the DiD
estimates themselves use ±90 calendar days. For the 2024 ETF event the treated
group is BTC and ETH — and I note only Bitcoin ETFs were actually approved that
day, so ETH is in the group by construction, not because it was ETF-eligible."

**Panel 10 — DiD numbers.**
"The ETF DiD is +0.21 but imprecise, t about 1.6. The China-ban DiD is
essentially zero. The pre-trend slopes I show are descriptive — log-RV units per
calendar day, compared to an arbitrary 0.005 line, not formal tests. So I
deliberately do NOT say either event 'passes parallel trends'; a market-wide
shock has no clean control group."

**Panel 11 — Limitations & provenance.**
"To be upfront: the lead-instrument placebo is larger than the contemporaneous
one, which raises exclusion concerns — it doesn't prove the instrument invalid,
but the causal interpretation stays unverified. A non-significant Sargan is not
proof of a valid exclusion, especially since classical Sargan isn't
cluster-robust. With only about ten coins, cluster inference is approximate. No
market-beating or first-in-literature claim. Data are Binance daily klines with
5-minute realized variance; every number here is recomputed from the frozen
results and logged in the source audit."
