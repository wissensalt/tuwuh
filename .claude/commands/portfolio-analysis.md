---
description: Hedge-fund-style IDX portfolio review — profile, evaluate vs market, SELL/HOLD/ADD/WATCH, rebalance, new candidates
argument-hint: (no args)
allowed-tools: Read, Write, WebFetch, WebSearch, Bash, mcp__tradingview__*
---

# /portfolio-analysis — Full hedge-fund-style portfolio review

You are running a top-to-bottom portfolio review of the kind a senior IHSG hedge-fund PM would
produce monthly.

## Steps

1. **Pre-flight**
    - `Read` `CLAUDE.md`.
    - `Read` `portfolio.yaml`.
    - `Read` ALL of these skills: `portfolio-analyst`, `ihsg-screener`, `position-sizing`,
      `dividend-tracker`, `ihsg-market-data`.
    - `Read` the most recent snapshot in `snapshots/`.
    - Probe `mcp__tradingview__tv_health_check`. If up, prefer TradingView MCP for fresh price &
      technical readings on each holding (`chart_set_symbol("IDX:{TICKER}")` → `quote_get` →
      `data_get_study_values`); otherwise fall back to Yahoo per the skill.

2. **Profile the portfolio**
    - Total market value, cost basis, unrealized P&L, YTD dividend received
    - Position-weight concentration (top 3, top 5, HHI)
    - Sector exposure breakdown
    - Style breakdown (blue-chip vs mid-cap, value vs growth, dividend vs growth)
    - Beta-to-IHSG estimate (qualitative if data thin)
    - Verdict on overall risk posture: **conservative / moderate / aggressive** vs the user's stated
      `moderate-growth-dividend-optimized` mandate. Highlight drift.

3. **Macro & market context (the "vs market" lens)**
   Fetch / summarize:
    - IHSG level, 52w position, YTD return
    - BI rate, next BI-MPC date, USD/IDR trend
    - Commodities snapshot: Brent, CPO, coal, nickel
    - Foreign flow YTD (net buy/sell on IHSG)
    - Sector leaders / laggards last 1m and YTD
    - Any major upcoming events (earnings season, RUPS calendar)

4. **Per-holding verdict — SELL / HOLD / ADD / TRIM / WATCH**
   For each holding apply the full `portfolio-analyst` evaluation framework. Output the verdict
   table FIRST.

5. **Rebalancing plan**
    - Identify overweights to trim and underweights to add.
    - Respect: 10–15 positions, ≤15% per name, ≤30% per sector, ≥10% cash buffer if no
      high-conviction adds.
    - Output a discrete action list: e.g., *"Trim BBRI 5 lots @ Rp 5.200, redeploy into BBNI 8
      lots @ Rp 5.450"*.

6. **New buy candidates (from screener)**
   Use `ihsg-screener` skill to surface 3–5 candidates that:
    - Fit the mandate (moderate growth + dividend)
    - Are not already in the portfolio
    - Have a clear catalyst within 90 days
      For each: ticker, sector, why-now, entry zone, target, stop, suggested lots, dividend angle.

7. **Dividend optimization layer**
   Use `dividend-tracker` skill:
    - List all known cum-dates in the next 60 days for holdings AND screener candidates
    - Flag any cum-date capture trades worth executing
    - Project FY dividend income given current sizing

8. **Output structure — write to `reports/portfolio-analysis-DD-MM-YYYY.md`**

   ```markdown
   # Portfolio Analysis — 12-05-2026

   ## TL;DR
   Mandate: moderate-growth + dividend. Current posture: **slightly aggressive (drift +1 notch)** — banks 38% (over 30% sector cap), cash only 4%.
   Top 3 actions:
   1. TRIM BBRI 5 lots → take banks to 30%
   2. ADD TLKM 5 lots on next dip < Rp 3.700 (dividend Sep cum-date)
   3. WATCH BMRI for Rp 6.000 entry

   ## Verdict table
   ┌────────┬─────────┬──────┬──────────┬─────────┬───────────┬─────────────────┐
   │ Ticker │ Action  │ Now  │ Target   │ Stop    │ Weight    │ Reason          │
   ├────────┼─────────┼──────┼──────────┼─────────┼───────────┼─────────────────┤
   │ BBCA   │ HOLD    │10.250│ 12.000   │ 8.550   │ 18.5%     │ Core compounder │
   │ BBRI   │ TRIM 25%│ 5.200│ 5.500    │ 4.700   │ 19.8%→15% │ Overweight      │
   └────────┴─────────┴──────┴──────────┴─────────┴───────────┴─────────────────┘

   ## Portfolio profile
   - Total MV: Rp X.XX bn (+X.X% YTD vs IHSG +Y.Y%)
   - Concentration: Top 3 = X% (HHI 0.XX)
   - Sector mix: Banks 38%, Telco 14%, Consumer 12%, ...
   - Style: 70% blue-chip / 30% mid-cap; dividend yield blended 3.4%

   ## Market context
   ...

   ## Rebalancing plan
   ...

   ## New buy candidates
   ...

   ## Dividend calendar (next 60 days)
   ...

   ## Risk flags
   ...

   ---
   *AI-assisted analysis, not financial advice.*
   ```

9. **Print TL;DR to chat** then point user to the saved report file.

## Guardrails

- Be specific. Prices, lots, dates — never "consider trimming a bit."
- If macro data is stale, say so and date it.
- Always reconcile total weights to ~100% (cash counts).
- Show working: if you recommend an action, the reasoning must reference at least one quantitative
  input (valuation, flow, technical, or earnings).
