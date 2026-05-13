---
name: position-sizing
description: Decide how many lots to buy/trim per recommendation, given portfolio size, conviction, volatility, and mandate constraints. Use whenever an action requires a quantity.
---

# position-sizing skill

Turns a verdict ("ADD BBCA") into a concrete number of lots that respects the mandate.

## Inputs

- Total portfolio NAV (market value + cash)
- Cash available (idle_idr)
- Conviction (1–5) from `portfolio.yaml` or the recommendation
- Current weight of the ticker (0 if new)
- Ticker volatility proxy (use ATR14 % of price, or fall back to 1m realized stdev)
- Mandate caps (from `CLAUDE.md`):
    - Max single name: 15% (12% target, 15% hard cap)
    - Max sector: 30%
    - Min cash buffer: 5%
    - Target name count: 10–15

## Base size formula

```
target_weight = base_weight × conviction_multiplier × volatility_adjuster
```

| Conviction | base_weight | multiplier                  |
|------------|-------------|-----------------------------|
| 5          | 12%         | 1.00                        |
| 4          | 9%          | 1.00                        |
| 3          | 6%          | 1.00                        |
| 2          | 4%          | 1.00 (watch-only typically) |
| 1          | 0%          | 0    (avoid)                |

Volatility adjuster (using ATR14% of price, or 1m stdev):

- < 2% (low vol) → ×1.10
- 2–4% (normal) → ×1.00
- 4–6% (high) → ×0.80
- > 6% (very high) → ×0.60

Then cap at the mandate hard limits.

## From weight to lots

```
target_idr  = target_weight × total_nav
lots        = floor( target_idr / (current_price × 100) )
```

Adjust to nearest practical lot count (e.g., don't recommend 1 lot if it's < Rp 500.000 — too small
to matter).

## For ADD / BUY

```
delta_lots = target_lots - current_lots
```

If `delta_lots × current_price × 100 > available_cash`, scale down or stage:

- Stage 1: 60% now
- Stage 2: 40% on next pullback to entry zone lower bound

## For TRIM / SELL

- TRIM 25%: round to nearest integer lot count (favor selling more not less when between).
- TRIM 50%: same.
- SELL: full position, ALL lots.

## Hard rules

1. Never recommend lots that breach: 15% single name, 30% sector, < 5% cash.
2. Never recommend AVERAGE DOWN that takes a name above its target weight.
3. If a recommended ADD would push portfolio to 16 names (above target), pair it with a TRIM/SELL on
   a low-conviction holding.
4. For a brand-new name, default to 60% of target weight at first entry (build conviction with
   execution, not commitment).
5. If cash buffer would fall below 5%, scale all adds proportionally to preserve it.

## Output

Always present sizing as:

```
ADD BBCA: 3 lots (current 10 → target 13)
  - Cost: 3 × 100 × Rp 10.250 = Rp 3.075.000
  - Weight: 12% → 15.5% (at cap, no further adds without TRIM elsewhere)
  - Cash after: Rp X (Y% of NAV)
  - Stage: Buy 2 lots now @ Rp 10.250, 1 lot on pullback ≤ Rp 9.950
```
