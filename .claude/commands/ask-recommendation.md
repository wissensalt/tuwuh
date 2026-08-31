---
description: Ask the AI fund manager what to do with a specific ticker (or the whole portfolio if no arg)
argument-hint: [ TICKER ]
allowed-tools: Read, Write, WebFetch, WebSearch, Bash, mcp__tradingview__*
---

# /ask-recommendation — Per-ticker or whole-portfolio recommendation

User input: `$ARGUMENTS` (a single ticker like `BBCA`, or empty for the whole portfolio)

## Steps

1. **Pre-flight**
    - `Read` `CLAUDE.md`.
    - `Read` `portfolio.yaml`.
    - `Read` `.claude/skills/portfolio-analyst/SKILL.md`,
      `.claude/skills/ihsg-market-data/SKILL.md`, `.claude/skills/position-sizing/SKILL.md`.
    - Find the latest snapshot in `snapshots/` if available (`ls snapshots/ | sort | tail -1` via
      Bash).
    - Probe `mcp__tradingview__tv_health_check`. If available, use it as the live source for price,
      OHLCV, and indicator readings; otherwise fall back to Yahoo / Stockbit per the skill.

2. **Scope**
    - If `$ARGUMENTS` is a single ticker → focused recommendation on that ticker (whether owned or
      watchlist or brand-new).
    - If `$ARGUMENTS` is empty → recommendation per holding + summary verdict.

3. **For each ticker in scope, gather**
    - Live price, day/week/month change, 52w range
    - Valuation: PE, PBV, EV/EBITDA — compare to 3 closest peers and to 5y average
    - Earnings trend (last 4 quarters YoY)
    - Dividend yield, payout ratio, payment history (consistent? growing?)
    - Foreign net flow last 5 / 20 trading days
    - Top broker accumulators / distributors (last 5 days)
    - Recent news catalysts (last 14 days)
    - Technical: support/resistance, RSI, MA20/50/200, volume profile.
      **Prefer TradingView MCP** when up: `chart_set_symbol("IDX:{TICKER}")` → `chart_set_timeframe("D")`
      → `data_get_study_values` for RSI/MACD/EMA20/50/200/BB → `data_get_ohlcv {summary:true}`
      → `data_get_pine_lines` if a levels/pivots indicator is loaded for S/R.
    - Position context (if owned): avg_price, unrealized P&L, distance to stop & target, position
      weight

4. **Decide action** using the vocabulary in `CLAUDE.md`:
   BUY / ADD / HOLD / TRIM / SELL / WATCH / AVERAGE DOWN.

   Apply position-sizing rules from the skill (max 15% any single name, max 30% per sector for a
   moderate-growth mandate).

5. **Output — action-first**

   ```markdown
   # Recommendation — {TICKER or "Whole Portfolio"} — 12-05-2026

   ## Verdict

┌────────┬─────────┬──────────────┬──────────────┬──────────────┬───────────┐
│ Ticker │ Action │ Entry/Target │ Stop-Loss │ Size (lots)  │ Conviction│
├────────┼─────────┼──────────────┼──────────────┼──────────────┼───────────┤
│ BBCA │ HOLD │ Tgt Rp 12.000│ Rp 8.550 │ Keep 10 lots │ 5/5 │
│ ASII │ TRIM 50%│ Sell Rp 5.200│ Stop Rp 4.700│ 5 → 2 lots │ 2/5 │
└────────┴─────────┴──────────────┴──────────────┴──────────────┴───────────┘

## Reasoning

**BBCA (HOLD)** — Q1 net profit +12% YoY, ROE 22%, foreign net buy 5 days running. Already at
full size; no add until pullback to Rp 9.800 support.

**ASII (TRIM 50%)** — Auto demand softening (Apr wholesale -8% YoY), broker net sell trend,
breaking below MA50. Lock half the gain, re-evaluate at Rp 4.700.

## Risk flags

• USD/IDR weakness pressuring import-heavy names (ASII, INDF watch)
• BI rate hold expected, banks resilient

   ```

6. **Save report**
   Write to `reports/recommendation-{ticker|portfolio}-DD-MM-YYYY.md`.

7. **Closing disclaimer**
   *"This is AI-assisted analysis, not financial advice. Verify with your own due diligence."*

## Guardrails

- If the ticker isn't in `portfolio.yaml` and isn't a valid IDX ticker, ask the user to confirm.
- Never recommend AVERAGE DOWN on a position already > target size.
- Be honest about uncertainty. If data is stale or thin, say so.
