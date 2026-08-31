---
description: Forward-looking market analysis — what's about to uptrend, why, when, and the best entry price
argument-hint: [ TICKER ]
allowed-tools: Read, Write, WebFetch, WebSearch, Bash, mcp__tradingview__*
---

# /market-analysis — Early-mover market scan

User input: `$ARGUMENTS` (a specific ticker, or empty for full universe scan).

The goal is **early information** — to identify uptrend candidates BEFORE the crowd, so the user can
enter at a better price.

## Steps

1. **Pre-flight**
    - `Read` `CLAUDE.md`.
    - `Read` `.claude/skills/ihsg-market-data/SKILL.md`, `.claude/skills/ihsg-screener/SKILL.md`.
    - `Read` `portfolio.yaml` (to deduplicate already-owned names).
    - Probe `mcp__tradingview__tv_health_check`. If OK, prefer TradingView MCP for live quotes,
      OHLCV summaries, indicator readings (RSI/MACD/EMA/BB), and chart screenshots. If not OK,
      fall back to Yahoo / Stockbit as documented in the skill. Note availability in the report.

2. **Macro & flow setup (whole-market view, always)**
   Fetch & summarize:
    - IHSG technical state (above/below MA20/50/200, trend channel)
    - BI rate path, USD/IDR direction
    - Commodity drivers: Brent, CPO, coal, nickel, gold
    - Foreign flow last 5 / 20 days (net buy/sell, top names)
    - Sector rotation: which sectors are leading the last 1w / 1m / 3m, and which are bottoming
    - Upcoming macro events in next 30 days (BI-MPC, US FOMC, China PMI, IDX earnings season)

3. **Leading signal scan** (priority signals per user preference)
    - **Foreign flow & broker accumulation**: net foreign buy 5d & 20d, broker IDs with sustained
      accumulation patterns, unusual volume (today vs 20d avg > 2x).
    - **Sector rotation + macro**: tilt toward sectors aligned with current macro (e.g., USD/IDR
      weakness → exporters CPO/coal; BI cuts → property/banks; commodity rally → miners).
    - Cross-reference both signals to surface conviction names.

4. **If `$ARGUMENTS` is a specific ticker**
   Deep-dive that ticker through all the above lenses. When TradingView MCP is available, run:
   `chart_set_symbol("IDX:{TICKER}")` → `chart_set_timeframe("D")` → `chart_get_state` →
   `quote_get` → `data_get_study_values` (read RSI, MACD, EMA20/50/200, BB) →
   `data_get_ohlcv {summary:true}` → optionally `data_get_pine_lines` for any S/R levels indicator
   loaded on the chart → `capture_screenshot {region:"chart"}` and embed the path in the report.
   Output:
    - **What** is it (sector, market cap, business in 1 line)
    - **Why** is it set up to uptrend (3–5 bullets: catalysts, flows, valuation, technical)
    - **When** to expect the move (next 1–4 weeks vs 1–3 months) — tied to a specific catalyst or
      technical trigger
    - **Best entry price** — define an entry zone (e.g., "Rp 4.500–4.650"), and the technical
      invalidation (stop below Rp 4.350)
    - **Target** (12-month base case) and **expected return** including dividend if applicable
    - Confidence (1–5) and key risks

5. **If `$ARGUMENTS` is empty**
   Surface the top 5–8 uptrend candidates across IHSG. Same fields per name, table-first.

6. **Output — write to `reports/market-analysis-{ticker|all}-DD-MM-YYYY.md`**

   ```markdown
   # Market Analysis — {TICKER or "IHSG"} — 12-05-2026

   ## Macro snapshot
   IHSG 7.234 (+0.85%, above MA50). USD/IDR 16.250 (weakening trend). BI rate 6.00%, hold expected.
   Sector leaders 1m: Energy +6%, Banks +3%. Laggards: Property -4%, Consumer -2%.
   Foreign net YTD: -Rp 12 tn (selling), last 5d: +Rp 850 bn (turning).

   ## Early-mover table
   ┌────────┬─────────┬───────────────┬─────────────┬───────────┬─────────┬───────┐
   │ Ticker │ Sector  │ Entry zone    │ Target      │ Stop      │ Horizon │ Conf  │
   ├────────┼─────────┼───────────────┼─────────────┼───────────┼─────────┼───────┤
   │ INCO   │ Mining  │ Rp 3.800–3.950│ Rp 4.800    │ Rp 3.600  │ 1–3m    │ 4/5   │
   │ AKRA   │ Energy  │ Rp 1.380–1.420│ Rp 1.650    │ Rp 1.330  │ 1–2m    │ 4/5   │
   └────────┴─────────┴───────────────┴─────────────┴───────────┴─────────┴───────┘

   ## Per-ticker reasoning

   ### INCO — Mining (Nickel)
   **What**: Vale Indonesia, nickel miner with HPAL JV catalyst.
   **Why uptrend**: (1) Nickel price bottoming at $15.500/t, China stimulus tailwind. (2) Foreign net buy 8 of last 10 days. (3) Volume +180% vs 20d avg yesterday — accumulation signal. (4) PBV 1.1x vs 5y avg 1.6x — undervalued. (5) USD strength benefits IDR-cost producer.
   **When**: 1–3 months, trigger = nickel > $16.500/t OR breakout above Rp 4.000.
   **Best entry**: Rp 3.800–3.950, average in if it pulls to Rp 3.700. Invalidate < Rp 3.600.
   **Target**: Rp 4.800 base, Rp 5.400 bull. +20% to +37%.
   **Risks**: China demand disappointment, nickel oversupply from Indonesia HPAL expansions.

   ## Risk flags
   ...
   ```

7. **Print the table + 1-paragraph summary** to chat; point user to the saved report.

## Guardrails

- The phrase "early information" means a clear, observable, time-stamped signal — not vibes. Cite
  the actual flow number, broker tape, or sector return.
- If signals are weak or mixed, SAY SO and reduce the candidate list rather than padding.
- Never recommend an "entry price" that is the current price — always define a zone with a
  meaningful edge to current.
- Append: *"AI-assisted analysis, not financial advice."*
