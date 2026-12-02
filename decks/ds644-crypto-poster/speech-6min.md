# 6-minute presentation script — "Does Volatility Cause Volatility?"

DS644 Advanced Econometrics · 이초록 (Chorok Lee), Student 20253974
Target: ~6:00 in the 8-minute slot. The spoken text is ~680 words (~4:50 at
140 wpm); the remaining ~70 seconds are deliberate pauses for the four diagram
walk-throughs (Fig. 2 instrument, Fig. 3 first stage, Fig. 4 table, Fig. 6 DiD)
— budget ~15–20 s each, pointing as you speak. Do not rush the last two
sections; if short on time, cut the DiD detail (panel marked ✂).
English. Lead with the research question (grader Q1). Keep every honest caveat.
Timings are cumulative cues, not spoken.

---

**[0:00 — Hook + research question]**
"Everyone who trades crypto knows that calm days and wild days come in streaks —
if a coin is volatile today, it tends to stay volatile tomorrow. My question is
whether that is *causal*: does a coin's own volatility today actually *raise* its
volatility tomorrow, once I deal with the fact that the two are tangled together?
That's the empirical question this poster answers."

**[0:40 — The answer, up front]**
"Let me give you the answer first. Using an instrumental-variables design on ten
major coins over about six years, the persistence coefficient is about 0.71, and
it's stable whether I run OLS, fixed effects, or two-stage least squares. But I'm
going to be honest about how far that number goes: I present it as a
causally-motivated estimate whose causal interpretation stays *unverified* —
because one of my own falsification checks pushes back on it. I'll show you that."

**[1:25 — Data and the core regression]**
"The data: one observation is one coin on one day — ten coins, daily, 2020 to
late 2025, about twenty-one thousand coin-days. Two separate inputs: daily
returns from Binance daily candles, and a separately-imported five-minute
realized-variance series. Realized variance is just how much a coin bounced that
day — square its five-minute returns and sum them. The regression is simple:
next-day log realized variance on today's own log realized variance, with coin
and day fixed effects. Everything rests on trusting that one coefficient."

**[2:15 — Why a naive regression isn't causal]**
"Why can't I just run that and call it causal? Two reasons. First, common
drivers: market-wide forces move today's and tomorrow's volatility together, so
I'd be picking up confounding, not just persistence. Second, measurement error:
realized variance is a noisy proxy for true volatility. Either one biases the
causal reading. So I need an instrument."

**[2:55 — The instrument]**
"My instrument is the rest of the market. On a turbulent day the whole market is
turbulent, so the other coins' average volatility moves my coin's volatility
today — that's relevance. I take the log of the average raw realized variance of
the *other* coins that day. The exclusion hope is that the rest of the market
only reaches my coin's *tomorrow* through my coin's *today*. I want to be precise:
this is a candidate leave-one-out instrument, *not* a Bartik or shift-share
design — there are no exposure weights."

**[3:40 — First stage]**
"The first stage is strong — an F around 80 — but notice it's *negative*. Don't
read anything causal into the sign; it's mechanical. Hold the day's total
volatility roughly fixed, and if the other coins are high, my coin is relatively
low. What matters is that the instrument moves my regressor strongly, and it
does."

**[4:10 — Headline result + table]**
"Feeding that through two-stage least squares gives the headline: a persistence
coefficient of about 0.71, and — as the table shows — OLS, fixed effects, and
2SLS all land in the same place, around 0.70 to 0.71. A weighted-least-squares
check barely moves the point estimate. So the number is stable. I call it a
persistence coefficient, not a demonstrated causal effect."

**[4:40 — Robustness: choice + DiD]**  (~50 s)
"I stress-test it two ways. First, as a probability: a probit gives an average
marginal effect of about six percentage points per log-unit, and logit agrees in
sign — a local association, not a one-unit jump. Second, a difference-in-
differences around two shocks — the 2024 spot-ETF approval and the 2021 China
ban. This is a separate question, event effects on volatility, and it does *not*
validate my estimate — I read it as descriptive."

**[5:30 — Honest limitations + takeaway]**  (~55 s)
"Now the honesty. My main caveat: a lead-instrument sensitivity check comes out
*larger* than the actual — about 1.46 versus 0.71. That's a warning on exogeneity,
so I don't claim clean causality. A non-significant Sargan isn't proof of
validity, and with ten coins my cluster inference is approximate. Takeaway:
crypto volatility persistence is large and robust as an *estimate*, around 0.71 —
but I stop short of structural, and I've shown you why. Thank you — happy to take
questions."

**[~6:00]**

---

## Delivery notes
- If running long, cut the DiD sentences in [4:50] first — they're the most
  expendable and the poster carries them.
- If a grader only has time for one thing, give [0:40] (answer) + [5:25]
  (honest caveat) — that pairing is what distinguishes the project.
- Point at the instrument schematic during [2:55–3:40] and the results table
  during [4:10]; let the figures do the work while you talk.
- Numbers match `source_audit.json` (frozen results). Do not round β to "0.7"
  when a grader asks — say 0.708 (2SLS) / 0.705 (FE/OLS).
