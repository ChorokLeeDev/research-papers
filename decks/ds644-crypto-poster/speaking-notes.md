# Speaking notes — DS644 poster (A4→A0 panels)

Per-panel presenter notes. Each panel's slide already carries its question,
diagram, result and takeaway; these notes expand that same content so the talk
flows, and every panel hands off to the next. Plain fact first, then the honest
hedge. Numbers are the frozen/recomputed values in `source_audit.json`.

**Panel 1 — Title.**
"My question is whether a coin's volatility today causally raises its volatility
tomorrow. The short answer, up front: there's a strong persistence relationship,
about 0.71 — and I'll be honest about how far the causal reading goes."

**Panel 2 — The answer up front: β ≈ 0.71.**
"Leading with the conclusion. The research question: does own volatility today
raise volatility tomorrow, once I handle endogeneity — common market drivers and
a noisy volatility measure? The answer: the persistence coefficient is about 0.71
from 2SLS, 0.705 from fixed effects, and it's stable. The honest scope: a 2SLS
persistence estimate with an unverified causal interpretation — a placebo
lead-instrument comes out larger, which raises exclusion concerns. Let me walk
through the data and the regression that get us there."

**Panel 3 — What we measure, and on what data.**
"The setup in one place. Each observation is one coin on one day — ten coins,
daily, 2020 to late 2025, about 21,000 coin-days; unbalanced because Solana
lists later. Two separate data feeds: daily close-to-close returns from Binance
daily candles, and a separately imported daily realized-variance series built
from 5-minute returns — daily candles can't give intraday moves, so these are
genuinely distinct inputs. Realized variance is just how much a coin bounced that
day: square each 5-minute return, sum over the day. The regression, shown in the
timeline, is simple: next-day log RV on today's own log RV, with coin and day
fixed effects. Everything after this is about trusting that one coefficient."

**Panel 4 — Why the obvious regression isn't causal.**
"Why can't I just run that and call it causal? Two reasons. Common drivers:
persistent market-wide forces move today and tomorrow together — confounding.
Measurement error: realized variance only proxies the true volatility. Either one
can bias the causal reading, so I need an instrument: variation in today's
volatility plausibly unrelated to the error."

**Panel 5 — Borrow the rest of the market as an instrument.**
"The rest of the market supplies that variation. As the diagram shows: take the
other coins, average their raw realized variance, take the log — that's my
instrument z. The solid red connector is the estimated first-stage association:
the others' average moves my coin's volatility today. The dashed grey arrow is
the opposite — the possible bypass that threatens exclusion: shared market
drivers could affect tomorrow's RV outside today's own volatility, and exclusion
requires that route to be absent. I draw it dashed because it's a concern I
cannot rule out, not something I've established. And I'm careful NOT to call this
a Bartik or shift-share design: there are no exposure weights."

**Panel 6 — The instrument is strong (even if negative).**
"Is it relevant? Strongly — and don't be thrown by the minus sign. A strong
instrument only needs to move x predictably; direction doesn't matter. It's
negative for a bookkeeping reason: hold the day's total volatility roughly fixed,
and if the other coins are high, my coin is relatively low. The strength, F about
80, is what counts. The negative construction is why I stay cautious about
exclusion later — not a sign the instrument is broken."

**Panel 7 — So the persistence estimate is β ≈ 0.71.**
"Feed that through 2SLS: the persistence coefficient is about 0.71, and OLS,
fixed effects, and 2SLS all land in the same place. I call it a persistence
coefficient, not a demonstrated causal effect."

**Panel 8 — The same result, in one table.**
"Here are the same estimates as a proper regression table — five specifications
in columns, each coefficient with its clustered standard error in parentheses
beneath, then the fixed-effects rows, N, the first-stage F of 80, and the Sargan
p. Where the frozen results don't give me a standard error — fixed effects and
the over-ID row — I leave a dash rather than invent one. The asterisk on WLS
flags that the weighting is applied after unweighted demeaning, so it's not an
exact weighted FE fit. And the footnote is honest: clustering on ten coins is
approximate, and a non-significant Sargan is not proof the instrument is valid."

**Panel 9 — Does it survive reweighting? (WLS).**
"Now three ways to stress the estimate. First, weighting: down-weight the
noisiest days with inverse-RV weights. The point estimate barely moves — 0.68
versus 0.705 — and the standard error roughly doubles. This is a sensitivity
check; the larger SE does not establish any efficiency gain."

**Panel 10 — Does it hold as a probability? (choice).**
"Second, ask the same question as a probability. The rule in the diagram: a
'big-move day' is when tomorrow's absolute return exceeds that coin's own
90th-percentile absolute return — large positive and negative moves both count,
and the threshold comes from the coin's full history, so this is in-sample
association. Plain probit and logit, with the market term as an included control
— not IV-probit. The average marginal association is about 6.15 percentage points
per log-RV unit — a local slope, not a one-unit jump, and not causal."

**Panel 11 — A separate lens: event studies (DiD).**
"Third — and this one is separate from the IV work. As the timeline shows, a
difference-in-differences around two shocks: I compare treated coins' RV against a
comparison group, pre versus post, in a ±90-day estimation window (I plot ±60).
It asks whether an event shifted RV — it does not validate the persistence β. For
the 2024 ETF event the treated group is BTC and ETH, and only Bitcoin ETFs were
approved that day, so ETH is treated by construction, not because it was
ETF-eligible."

**Panel 12 — Where DiD is — and isn't — credible.**
"The evidence: the ETF effect is positive but imprecise, t about 1.6; the
China-ban effect is essentially zero. The pre-trend slopes in the table are
descriptive — log-RV units per calendar day, compared to an arbitrary 0.005 line,
not formal tests. So I deliberately do NOT say either event 'passes parallel
trends'; a market-wide shock has no clean control group. I report these as event
effects on RV, not a verdict on β."

**Panel 13 — What we can and cannot claim.**
"To close honestly: the lead-instrument placebo is larger than the
contemporaneous one, which raises exclusion concerns — it doesn't prove the
instrument invalid, but the causal reading stays unverified. A non-significant
Sargan isn't proof of a valid exclusion, especially since classical Sargan isn't
cluster-robust, and with only ten coins cluster inference is approximate. No
market-beating or first-in-literature claim. The data are daily Binance klines
plus a separate 5-minute realized-variance series, and every number here was
recomputed from the frozen results and logged in the source audit."
