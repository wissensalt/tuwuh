---
description: Initialize portfolio.yaml interactively — collect tickers, lots, avg price, then fetch live data
argument-hint: (no args)
allowed-tools: Read, Write, Edit, WebFetch, WebSearch, AskUserQuestion, Bash
---

# /init-portfolio — Bootstrap portfolio.yaml

You are initializing the master `portfolio.yaml` for an Indonesian Stock Exchange (IHSG) portfolio.

## Steps

1. **Pre-flight**
    - `Read` `CLAUDE.md` for project conventions.
    - `Read` `portfolio.template.yaml` for schema.
    - `Read` `.claude/skills/ihsg-market-data/SKILL.md` for fetching conventions.
    - Check if `portfolio.yaml` already exists. If yes, ask: overwrite, append, or abort.

2. **Collect holdings (interactive)**
   Use `AskUserQuestion` to ask the user how they want to provide holdings:
    - Paste a list (one ticker per line in format `TICKER LOTS AVG_PRICE BUY_DATE`)
    - Enter one ticker at a time
    - Start with empty portfolio (just cash)

   For each holding, collect: ticker, lots, avg_price, buy_date, thesis (optional), conviction (
   1–5).

3. **Collect cash**
   Ask the user for `idle_idr` (cash in RDN ready to deploy).

4. **Validate tickers against `ihsg-stock-list.csv` (canonical universe)**
   For each user-supplied ticker:
   ```bash
   awk -F';' -v t="<TICKER>" 'NR>1 && $1==t {print $1";"$2";"$5}' ihsg-stock-list.csv
   ```
   If the command prints nothing, flag the ticker as *"not in local IHSG list — verify spelling, or
   check if it's a newly listed name not yet in the CSV"*. Ask the user to confirm before
   proceeding.

   Capture `Company Name` and `Sector` from the CSV result and use them directly in
   `portfolio.yaml` (no need to web-fetch sector).

5. **Fetch live data for each ticker**
   For each ticker, use the `ihsg-market-data` skill to fetch:
    - `current_price`
    - `dividend_yield_pct` (trailing 12m)
    - `last_dividend_date`, `last_dividend_per_share`

   If a fetch fails, set to `null` and note it in `notes`.

6. **Apply defaults**
    - `stop_loss = avg_price * (1 + default_stop_loss_pct/100)` if user didn't set one. Round to
      nearest IDX tick.
    - `target_price = null` if user didn't set one (Claude will recommend in `/portfolio-analysis`).
    - `meta.created_at = meta.last_updated = today (DD-MM-YYYY)`.

7. **Write `portfolio.yaml`**
   Write the file in the same shape as `portfolio.template.yaml`. Validate the YAML parses (
   optional: run `python3 -c "import yaml; yaml.safe_load(open('portfolio.yaml'))"` via `Bash`).

8. **Print a summary table**

   ```
   Initialized portfolio.yaml — N holdings, Total Cost: Rp X, Cash: Rp Y
   ┌────────┬──────┬───────────┬───────────┬───────────┬───────────┐
   │ Ticker │ Lots │ Avg Price │ Now       │ Unrealized│ Conviction│
   ├────────┼──────┼───────────┼───────────┼───────────┼───────────┤
   │ BBCA   │ 10   │ Rp 9.500  │ Rp 10.250 │ +7.9%     │ 5         │
   └────────┴──────┴───────────┴───────────┴───────────┴───────────┘
   ```

9. **Closing note**
   Tell the user the next step is `/snapshot-portfolio` (recommended weekly) and
   `/portfolio-analysis` for a first review.

## Guardrails

- Never invent prices. If a fetch fails, leave `null`.
- Confirm before overwriting an existing `portfolio.yaml`.
- All amounts in IDR with Indonesian thousand-separator style (`Rp 8.450`).
