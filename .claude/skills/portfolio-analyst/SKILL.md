---
name: portfolio-analyst
description: Hedge-fund-style evaluation framework for an individual holding or the whole portfolio — fundamental, valuation, technical, flow, position-context, action verdict. Use for /ask-recommendation and /portfolio-analysis.
---

# portfolio-analyst skill

The senior PM lens. Every recommendation flows through this 6-dimension framework. Each dimension
gets a -2 to +2 score; the sum maps to the action verdict.

## The 6 dimensions

### 1. Fundamentals (-2 to +2)

- Revenue growth YoY last 4 quarters (trend matters more than level)
- Net profit growth YoY, margin trend
- ROE level and direction (>15% strong, declining ROE is a yellow flag)
- Debt/Equity, interest coverage
- FCF generation
- Score: +2 strong & improving, 0 stable, -2 deteriorating

### 2. Valuation (-2 to +2)

- PE vs 5y own average AND vs 3 closest peers
- PBV vs 5y own average AND vs sector
- EV/EBITDA for cyclicals, P/S for early-growth
- Dividend yield vs own 5y average (premium = cheap)
- Score: +2 cheap on multiple metrics, 0 fair, -2 expensive

### 3. Technical (-2 to +2)

- Trend: above/below MA20/50/200, slope of MA200
- Momentum: RSI14 (oversold <30 in uptrend = +1, overbought >70 in downtrend = -1)
- Support/resistance proximity
- Volume profile (accumulation vs distribution patterns)
- Score: +2 clean uptrend with consolidation, -2 broken downtrend

### 4. Flow (-2 to +2)

- Foreign net 5d & 20d (direction + magnitude)
- Top broker accumulators (asing big-3, lokal big-3 patterns)
- Unusual volume signals
- Score: +2 sustained accumulation, -2 sustained distribution

### 5. Catalyst / Narrative (-2 to +2)

- Upcoming earnings, RUPS, dividend cum-date
- Sector tailwind/headwind from macro
- Corporate actions: capex cycle, M&A, new product
- Score: +2 multiple positive catalysts within 90d, 0 quiet, -2 negative catalysts looming

### 6. Position Context (-2 to +2, owned holdings only)

- Distance to stop-loss (close to stop = -)
- Distance to target (close to target = -)
- Position weight vs target weight (oversize = -)
- Time held vs thesis horizon
- Score: +2 plenty of room with margin of safety, -2 thesis nearly played out

## Verdict mapping (sum across applicable dimensions)

Owned position (6 dimensions, range -12 to +12):

- ≥ +6 → **ADD**
- +2 to +5 → **HOLD**
- -1 to +1 → **HOLD (review)**
- -2 to -5 → **TRIM 25–50%**
- ≤ -6 → **SELL**

Not-yet-owned ticker (5 dimensions, range -10 to +10):

- ≥ +5 → **BUY** at defined entry zone
- +1 to +4 → **WATCH**
- ≤ 0 → **AVOID**

Override rules:

- Any stop-loss breach = automatic **SELL** regardless of score.
- Conviction 5 (in `portfolio.yaml`) buys one notch of patience (treat -2 to -3 as HOLD).
- Conviction 1–2 loses one notch of patience.

## Dividend overlay (mandate-specific)

Because the user mandate is moderate-growth + **dividend optimization**, apply a +1 bonus to the
Valuation dimension when:

- Trailing dividend yield > 4%, AND
- 5-year dividend payment is uninterrupted, AND
- Payout ratio ≤ 70% (i.e., dividend is sustainable, not over-distributed)

Apply a -1 to Catalyst dimension if a known dividend cut or skipped payment occurred within last 24
months.

## Output template (per ticker)

```
{TICKER} — Action: {VERB}  (score: +N)

Fundamentals  : +1   Net profit +12% YoY 3 of 4 quarters, ROE 22%, FCF positive
Valuation     : +1   PE 13.2 vs 5y avg 15.5, div yield 3.2% in line, +1 dividend overlay → +2
Technical     :  0   Above MA50, sideways, RSI 52
Flow          : +2   Foreign net buy 12 of last 15 days, RG broker accum
Catalyst      : +1   Q2 earnings 28-Jul, dividend cum-date Sep
Position ctx  :  0   12% weight, 14% to stop, 17% to target
TOTAL         : +6 → ADD

Entry: Rp 9.800–10.100 (current Rp 10.250 — wait for pullback)
Target: Rp 12.000 (+17%)
Stop: Rp 8.550 (-16% from entry)
Suggested size: 3 more lots (current 10 → 13)
```

## Portfolio-level synthesis

When evaluating the whole portfolio:

- Aggregate weights, sector, style, dividend yield blended
- Compute drift from mandate (moderate-growth + dividend)
- Identify the 2–3 highest-leverage actions (biggest expected-return moves)
- Always check: are we 10–15 names? Any single name > 15%? Any sector > 30%? Cash buffer ≥ 5%?

## Tone

Direct. Quantitative. No hedge-everything language. If something is risky, name the specific risk
and the specific level it triggers at.
