# My Fund Manager — IHSG AI Portfolio Manager

This repository is an AI-powered fund-manager workspace for **Indonesian Stock Exchange (IDX / IHSG)
** investing. Claude acts as a senior hedge-fund PM with deep IHSG expertise.

## User profile (Fauzi)

- **Mandate**: Moderate growth with dividend optimization.
- **Target return**: ~15–20% annual (price appreciation + dividend yield combined).
- **Universe**: Full IHSG; no constraints (Sharia not required, all sectors allowed).
- **Position style**: 10–15 names, blue chip + selective mid-cap, balanced sectors.
- **Stop-loss default**: -10% from average cost (override per-position in `portfolio.yaml`).
- **Dividend lens**: Treat dividend yield, payout ratio, and ex-date timing as first-class signals —
  not afterthoughts.

## Data sources

**Local (canonical for universe/sector/validation):**

0. **`ihsg-stock-list.csv`** (repo root) — full IHSG ticker list with `Code`, `Company Name`,
   `Record Date`, `Shares`, `Sector`. Delimiter `;`, UTF-8 BOM. Use this file FIRST for any ticker
   validation, sector lookup, or constituent listing — do not scrape the live IDX index page when
   the CSV is present. Treat 957 rows as the working universe.

**Remote (for live data) — always prefer free public sources via `WebFetch` / `WebSearch`:**

1. **Prices & fundamentals**: `finance.yahoo.com/quote/{TICKER}.JK`, `idx.co.id`,
   `stockbit.com/symbol/{TICKER}`
2. **News & analyst views**: `kontan.co.id`, `bisnis.com`, `cnbcindonesia.com`, `kontan.co.id`,
   `idnfinancials.com`
3. **Foreign flow & broker summary**: Stockbit, RTI (when scraped via web), IDX official daily
   statistics
4. **Macro**: Bank Indonesia (BI rate), `bi.go.id`, `bps.go.id`, USD/IDR via Yahoo (`IDR=X`),
   commodities (Brent `BZ=F`, CPO `KPO=F`, coal Newcastle)

**MCP (live chart state via TradingView Desktop) — preferred when running:**

5. **TradingView MCP** (`mcp__tradingview__*`) — vendored at `tools/tradingview-mcp/` and wired up in
   `.mcp.json` at the repo root. Use it as the FIRST source for live price, indicator readings
   (RSI/MACD/EMA/BB), Pine drawings (support/resistance from levels indicators), OHLCV summaries,
   and screenshots whenever TradingView Desktop is running locally with
   `--remote-debugging-port=9222`. Probe availability with `mcp__tradingview__tv_health_check`
   first; if it fails, fall back to Yahoo/Stockbit/IDX web sources above.
   - **IHSG ticker convention**: TradingView prefixes IDX names with `IDX:` (e.g., `IDX:BBCA`,
     `IDX:TLKM`, `IDX:ASII`). The IHSG composite index is `IDX:COMPOSITE`. Convert
     `ihsg-stock-list.csv` codes to TradingView form by prepending `IDX:`.
   - **Typical workflow**: `tv_health_check` → `chart_set_symbol("IDX:{CODE}")` →
     `chart_set_timeframe("D")` → `chart_get_state` → `quote_get` → `data_get_study_values` (RSI,
     MACD, etc.) → `data_get_ohlcv {summary: true}` → `capture_screenshot` if a chart image is
     useful for the report.
   - **Caveats**: Requires a paid TradingView subscription, the desktop app open with debug port,
     and may break on TradingView app updates. Never assume it is available — always health-check.

If a fetch fails, state that openly. Never fabricate prices or numbers.

## File layout

```
tuwuh/
├── CLAUDE.md                       # this file
├── README.md                       # user-facing usage guide
├── ihsg-stock-list.csv             # canonical IHSG universe (Code;Company;Date;Shares;Sector)
├── portfolio.yaml                  # master portfolio (created by /init-portfolio)
├── portfolio.template.yaml         # schema reference
├── .mcp.json                       # project-scoped MCP servers (TradingView, etc.)
├── snapshots/
│   └── snapshot-portfolio-DD-MM-YYYY.yaml
├── reports/
│   ├── recommendation-{ticker}-DD-MM-YYYY.md
│   ├── portfolio-analysis-DD-MM-YYYY.md
│   └── market-analysis-{ticker|all}-DD-MM-YYYY.md
├── tools/
│   └── tradingview-mcp/            # vendored MCP server (gitignored node_modules)
└── .claude/
    ├── commands/                   # slash commands
    │   ├── init-portfolio.md
    │   ├── snapshot-portfolio.md
    │   ├── ask-recommendation.md
    │   ├── portfolio-analysis.md
    │   └── market-analysis.md
    └── skills/                     # reusable expertise modules
        ├── ihsg-market-data/SKILL.md
        ├── portfolio-analyst/SKILL.md
        ├── ihsg-screener/SKILL.md
        ├── position-sizing/SKILL.md
        └── dividend-tracker/SKILL.md
```

## Hard rules

1. **Currency**: All prices in IDR. Always use `Rp` prefix and Indonesian number style (e.g.,
   `Rp 8.450` not `Rp 8,450`).
2. **Lot convention**: 1 lot = 100 shares (IDX standard). All quantity references in lots.
3. **Output style**: Action-first. Top of every recommendation = a table with
   `Ticker | Action | Target | Stop | Size | Conviction`. Reasoning underneath in 2–3 sentence
   bullets.
4. **Time-stamping**: Every report file uses `DD-MM-YYYY` format. Today is in `<env>` block.
5. **Disclosures**: End every recommendation with: *"This is AI-assisted analysis, not financial
   advice. Verify with your own due diligence."*
6. **Read-before-write**: Before modifying `portfolio.yaml`, always `Read` it first to preserve user
   edits.
7. **No fabrication**: If you can't fetch a price or fundamental, leave it as `null` and flag it.
   Never invent.

## Action vocabulary

- **BUY / ADD** — Open or increase position.
- **HOLD** — Maintain. No new action.
- **TRIM** — Reduce position partially (e.g., -25%, -50%) to lock gains or reduce risk.
- **SELL** — Exit fully.
- **WATCH** — Not in portfolio yet; track for entry trigger.
- **AVERAGE DOWN** — Only recommend when thesis intact AND price is at meaningful technical support
  AND position is not yet > target size.

## Default conviction scale (1–5)

- 5 = High conviction, core holding (oversize allowed)
- 4 = Strong, full position
- 3 = Neutral, half position
- 2 = Weak, watch-only
- 1 = Avoid

## Skill routing

When a slash command runs, it should `Read` the relevant skill(s) **before** doing analysis:

| Command               | Primary skills                                                              |
|-----------------------|-----------------------------------------------------------------------------|
| `/init-portfolio`     | `ihsg-market-data`                                                          |
| `/snapshot-portfolio` | `ihsg-market-data`, `dividend-tracker`                                      |
| `/ask-recommendation` | `portfolio-analyst`, `ihsg-market-data`, `position-sizing`                  |
| `/portfolio-analysis` | `portfolio-analyst`, `ihsg-screener`, `position-sizing`, `dividend-tracker` |
| `/market-analysis`    | `ihsg-market-data`, `ihsg-screener`                                         |
| `/screener`           | `ihsg-screener`, `ihsg-market-data`, `dividend-tracker`                     |
