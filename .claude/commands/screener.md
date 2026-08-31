---
description: Screen IHSG by sector — surface the best stocks by financials, outlook, dividend (≥4%), and fair valuation
argument-hint: [ SECTOR_KEY|ALL ]
allowed-tools: Read, Write, WebFetch, WebSearch, Bash, mcp__tradingview__*
---

# /screener — Sector-scoped best-in-class screener

User input: `$ARGUMENTS` — one of the sector keys below, `ALL`, or empty (treated as `ALL`).

## Argument mapping (IDX-IC)

| ARG key                      | CSV `Sector` label       | Coverage                                                         |
|------------------------------|--------------------------|------------------------------------------------------------------|
| `ENERGY`                     | `ENERGY`                 | Oil & gas, coal mining, energy services                          |
| `RAW_MATERIAL`               | `RAW MATERIAL`           | Metals & mining (non-coal), chemicals, building materials, paper |
| `PRIMARY_CONSUMER_GOODS`     | `CONSUMER_NON_CYCLICALS` | Food, beverages, tobacco, household staples                      |
| `NON_PRIMARY_CONSUMER_GOODS` | `CONSUMER_CYCLICALS`     | Retail, automotive, apparel, leisure                             |
| `HEALTH`                     | `HEALTH`                 | Pharmaceuticals, hospitals, healthcare equipment                 |
| `FINANCE`                    | `FINANCE`                | Banks, insurance, multifinance, securities                       |
| `PROPERTY`                   | `PROPERTY`               | Property developers, REIT-like, construction property            |
| `INFRASTRUCTURE`             | `INFRASTRUCTURE`         | Telecom, utilities, toll roads, ports, airports                  |
| `TRANSPORTATION`             | `TRANSPORTATION`         | Logistics, shipping, airlines, trucking                          |
| `INDUSTRIALS`                | `INDUSTRIALS`            | Manufacturing, machinery, capital goods, defense                 |
| `TECHNOLOGY`                 | `TECHNOLOGY`             | Software, internet, IT services, data centers                    |
| `ALL` (or empty)             | (all 11 above)           | Cross-sector top picks                                           |

## Steps

1. **Pre-flight**
    - `Read` `CLAUDE.md`.
    - `Read` `.claude/skills/ihsg-screener/SKILL.md` (esp. §Canonical universe and §Gates).
    - `Read` `.claude/skills/ihsg-market-data/SKILL.md` for fetching conventions.
    - `Read` `.claude/skills/dividend-tracker/SKILL.md` for dividend sustainability checks.
    - `Read` `portfolio.yaml` to mark already-owned names as `OWNED Nlots` (do NOT exclude them).
    - Confirm `ihsg-stock-list.csv` exists at repo root. If missing, stop and tell the user to add
      it.
    - Probe `mcp__tradingview__tv_health_check`. When available, use it for the
      flow/technical block on every passer (RSI, MA20/50/200, MACD, last price, ADTV from OHLCV
      summary) instead of round-tripping Yahoo for each ticker. This makes screening dramatically
      faster for `ALL` runs.

2. **Resolve scope**
    - Map ARG to its CSV `Sector` label using the table above. If ARG is unknown, list valid keys
      and stop.
    - If ARG = `ALL` or empty, target all 11 sectors.

3. **Build candidate universe from the CSV**
   Run via `Bash`:

   ```bash
   # Single sector (example: FINANCE)
   awk -F';' 'NR>1 && $5=="FINANCE" {print $1 ";" $2 ";" $4}' ihsg-stock-list.csv

   # RAW_MATERIAL (label contains a space)
   awk -F';' 'NR>1 && $5=="RAW MATERIAL" {print $1 ";" $2 ";" $4}' ihsg-stock-list.csv

   # ALL — every sector at once
   awk -F';' 'NR>1 {print $5 ";" $1 ";" $2}' ihsg-stock-list.csv
   ```

   The CSV is the canonical universe (957 IHSG tickers). Liquidity / quality filters from the
   skill (ADTV-20d ≥ Rp 5 bn, free float ≥ 20%, no UMA/suspension) are then applied per ticker via
   web data.

4. **Apply the 4 hard gates** (ALL must pass — no near-misses promoted)
    - **Gate 1 — Best financials**: ROE 5y avg > 15% AND profit positive 5/5y AND FCF positive ≥
      4/5y AND D/E < 1.0 (banks: NPL < 3% and CAR > 18% instead of D/E).
    - **Gate 2 — Best outlook**: at least one concrete forward catalyst in next 12 months AND
      consensus FY EPS growth > 0%.
    - **Gate 3 — Dividend ≥ 4%**: trailing 12m yield ≥ 4.0% AND 5y unbroken payment AND payout ratio
      30–70%.
    - **Gate 4 — Fair valuation**: PE TTM ≤ 5y own average AND PBV ≤ 5y own average AND not within
      5% of 52w high without breakout justification.

5. **Rank passers** using the skill's scoring blocks (quality / value / dividend / flow), applying
   the sector-rotation multiplier where relevant. For the flow/technical sub-score, if TradingView
   MCP is up, iterate passers with `chart_set_symbol("IDX:{TICKER}")` + `data_get_study_values`
   (RSI/MACD/EMA) + `quote_get` rather than per-ticker WebFetch.

6. **Trim to the count**
    - Single sector → top 5 (return fewer if fewer pass — do not pad).
    - `ALL` → top 10 across union, with diversification rule: at most 2 names from any one sector.

7. **Output — write to `reports/screener-{KEY}-DD-MM-YYYY.md`**

   ```markdown
   # Screener — {SECTOR or "ALL"} — 12-05-2026

   Mandate: moderate growth + dividend ≥ 4% + fair valuation.
   Universe source: ihsg-stock-list.csv ({N constituents in sector} → {M passed all 4 gates} → top {K} shown).

   ## Best-in-class table

   ┌────────┬─────────────────────────────┬─────────┬───────────┬───────────┬──────────┬─────────┬───────────┬──────────┐
   │ Ticker │ Company                     │ Sector  │ Price     │ Entry zone│ Target   │ Yield   │ PE / PBV  │ Owned?   │
   ├────────┼─────────────────────────────┼─────────┼───────────┼───────────┼──────────┼─────────┼───────────┼──────────┤
   │ BBNI   │ Bank Negara Indonesia Tbk.  │ Finance │ Rp 5.450  │ 5.200–5.400│ Rp 6.400│ 5.1%    │ 8.4 / 1.2 │ —        │
   │ TLKM   │ Telkom Indonesia (Persero)  │ Infra   │ Rp 3.780  │ 3.650–3.750│ Rp 4.500│ 5.8%    │ 13.1/2.4  │ OWNED 20L│
   └────────┴─────────────────────────────┴─────────┴───────────┴───────────┴──────────┴─────────┴───────────┴──────────┘

   ## Per-name reasoning

   ### BBNI — Bank Negara Indonesia Tbk. — Finance
   **Financials (gate 1)**: ROE 5y avg 17.2%, NPL 2.3%, CAR 21%, FCF positive all 5y.
   **Outlook (gate 2)**: BI-rate cut narrative (1H 2026), corporate loan growth +11% YoY. Consensus FY EPS +13%.
   **Dividend (gate 3)**: Trailing yield 5.1%, 9y unbroken, payout 55%, growing.
   **Valuation (gate 4)**: PE 8.4 vs 5y avg 10.2; PBV 1.2 vs 5y avg 1.5. ~18% below consensus target.
   **Flow & technical**: Foreign net buy 14 of last 20 days; above MA200, RSI 56.
   **Entry**: Rp 5.200–5.400. **Target**: Rp 6.400 (+18% + 5% div ≈ 23%). **Stop**: Rp 4.900.
   **Catalyst window**: BI-MPC 18-Jun-2026, Q2 earnings 25-Jul.
   **Risks**: Asset quality if rate cut delayed, FX volatility.

   ## Sector summary (when ARG = single sector)
   Sector index 1m / 3m / YTD vs IHSG.
   Sector tailwinds and headwinds.

   ## Honorable mentions (failed exactly one gate — for transparency only)
   - BMRI — failed Gate 4 (PE 11.5 vs 5y avg 10.8, slightly stretched)
   - ANTM — failed Gate 3 (yield 2.8%, below 4% threshold)

   ---
   *AI-assisted analysis, not financial advice. Verify independently.*
   ```

8. **Print to chat** — table only + 1-paragraph summary, then point to the saved report.

## Guardrails

- **CSV is the canonical universe.** Do not invent tickers; do not scrape the live IDX page when the
  CSV is present.
- If the user passes a ticker not in the CSV anywhere, flag it explicitly.
- **Hard gates are hard.** Return fewer than 5 if necessary — never pad.
- If a sector has zero passers, state: *"No names in {SECTOR} cleared all 4 gates as of {date}.
  Closest near-misses listed below."*
- Use the CSV's `Company Name` in the output table (gives the user fuller context than just a
  4-letter ticker).
- Banks use NPL + CAR in place of D/E for Gate 1.
- For `ALL`: max 2 names per sector in the top-10.
- Never re-rank by recent price momentum alone.
