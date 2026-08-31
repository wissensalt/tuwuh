---
description: Capture today's portfolio snapshot (prices, dividends, P&L) and update master portfolio.yaml
argument-hint: (no args)
allowed-tools: Read, Write, Edit, WebFetch, WebSearch, Bash, mcp__tradingview__*
---

# /snapshot-portfolio — Daily/weekly snapshot

You are taking a point-in-time snapshot of the portfolio, writing it to
`snapshots/snapshot-portfolio-DD-MM-YYYY.yaml`, and then updating `portfolio.yaml` with the latest
live fields.

## Steps

1. **Pre-flight**
    - `Read` `CLAUDE.md`.
    - `Read` `portfolio.yaml`. If missing, tell user to run `/init-portfolio` first.
    - `Read` `.claude/skills/ihsg-market-data/SKILL.md` and
      `.claude/skills/dividend-tracker/SKILL.md`.
    - Get today's date from `<env>` (DD-MM-YYYY).

2. **Fetch live data per holding**
   Probe `mcp__tradingview__tv_health_check` first. If OK, use TradingView MCP for the price /
   change / volume block: for each holding, `chart_set_symbol("IDX:{TICKER}")` → `quote_get` →
   `data_get_ohlcv {summary:true}` (52w high/low, 20d avg vol). Dividend yield still comes from
   Yahoo/Stockbit since TradingView Desktop doesn't expose payout cleanly. If TradingView is down,
   fall back to Yahoo per `ihsg-market-data`.

   For each ticker in `holdings`:
    - `current_price` (latest close)
    - `day_change_pct`
    - `52w_high`, `52w_low`
    - `volume_today`, `avg_volume_20d`
    - `dividend_yield_pct` (trailing 12m)
    - Check for new dividends since `last_dividend_date` — if found, capture cum-date, ex-date,
      payment date, per-share amount.

3. **Compute per-holding metrics**
    - `market_value = lots * 100 * current_price`
    - `cost_basis = lots * 100 * avg_price`
    - `unrealized_pnl = market_value - cost_basis`
    - `unrealized_pnl_pct = unrealized_pnl / cost_basis * 100`
    - `position_weight_pct = market_value / total_portfolio_value * 100`
    - `dividend_received_this_period` (if new dividend detected since last snapshot)

4. **Write `snapshots/snapshot-portfolio-DD-MM-YYYY.yaml`**

   Structure:
   ```yaml
   snapshot_date: "DD-MM-YYYY"
   ihsg_close: 7234.56
   ihsg_day_change_pct: 0.85
   usd_idr: 16250
   bi_rate_pct: 6.00
   total_market_value_idr: ...
   total_cost_basis_idr: ...
   total_unrealized_pnl_idr: ...
   total_unrealized_pnl_pct: ...
   cash_idle_idr: ...
   ytd_return_pct: ...        # vs portfolio.yaml meta.created_at value
   ytd_dividend_idr: ...
   holdings:
     - ticker: BBCA
       lots: 10
       avg_price: 9500
       current_price: 10250
       day_change_pct: 0.49
       market_value: 10250000
       cost_basis: 9500000
       unrealized_pnl: 750000
       unrealized_pnl_pct: 7.89
       position_weight_pct: 18.5
       dividend_yield_pct: 3.2
       new_dividend: null      # or { cum_date, ex_date, payment_date, per_share, total }
       distance_to_stop_pct: -14.5
       distance_to_target_pct: 17.0
   alerts:
     - "ASII -8% from cost, approaching stop-loss"
     - "TLKM ex-dividend on 22-05-2026 (Rp 130/share)"
   ```

5. **Update `portfolio.yaml`**
   Update only these fields per holding (preserve `thesis`, `notes`, `conviction`, `target_price`,
   etc. — never touch them unless user asked):
    - `current_price`
    - `dividend_yield_pct`
    - `last_dividend_date`, `last_dividend_per_share` (if a new dividend was captured)
    - `total_dividend_received` (add new dividend if any)

   Update top-level:
    - `meta.last_updated = today`
    - `cash.total_dividend_received_ytd` (accumulate)

   **Use `Edit`, not `Write`** — preserve all user-edited fields exactly.

6. **Print snapshot summary**
   Action-first table:
   ```
   Snapshot 12-05-2026 — Total: Rp X.XX bn  |  YTD: +X.X%  |  vs IHSG: +X.X%

   ┌────────┬───────────┬───────────┬─────────┬──────────┬──────────┬─────────────────────┐
   │ Ticker │ Avg Price │ Now       │ Day %   │ Total %  │ Weight   │ Distance            │
   ├────────┼───────────┼───────────┼─────────┼──────────┼──────────┼─────────────────────┤
   │ BBCA   │ Rp 9.500  │ Rp 10.250 │ +0.49%  │ +7.89%   │ 18.5%    │ Stop -14.5%/Tgt +17%│
   └────────┴───────────┴───────────┴─────────┴──────────┴──────────┴─────────────────────┘

   Alerts:
   • ASII approaching stop-loss (-8% from cost)
   • TLKM cum-date 22-05-2026, Rp 130/share

   Saved: snapshots/snapshot-portfolio-12-05-2026.yaml
   ```

## Guardrails

- If a price fetch fails, keep the previous `current_price` in `portfolio.yaml` and flag the failure
  in the snapshot's `alerts`.
- Never modify `avg_price`, `lots`, `buy_date`, `thesis`, `conviction`, or `target_price` in
  `portfolio.yaml`. Those are user-owned.
- If the same snapshot date file already exists, overwrite it after asking the user (or
  auto-overwrite if it's the same day — that's a re-run).
