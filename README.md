# tuwuh

AI-powered fund-manager workspace for the **Indonesian Stock Exchange (IHSG)**.
Claude plays a senior hedge-fund PM. You drive with five slash commands.

## Mandate

Moderate growth + dividend optimization. Target **15–20% annual** (price + dividend combined). 10–15
positions, full IHSG universe.

## Quick start

```bash
# 1. From inside the tuwuh folder, open Claude Code.
claude

# 2. Bootstrap your portfolio (interactive).
/init-portfolio

# 3. Take a snapshot today (and weekly going forward).
/snapshot-portfolio

# 4. Get a full hedge-fund-style review.
/portfolio-analysis

# 5. Per-ticker drilldown.
/ask-recommendation BBCA

# 6. Forward-looking market scan.
/market-analysis            # whole universe
/market-analysis INCO       # single name deep-dive

# 7. Sector-scoped best-in-class screener.
/screener FINANCE           # top 5 names in Finance passing all 4 gates
/screener                   # top 10 across all 11 sectors (max 2/sector)
```

## The 6 commands

| Command                        | What it does                                                                                                                                             | Output                                                                    |
|--------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| `/init-portfolio`              | Interactive bootstrap: ask for tickers, lots, avg price, fetch live data, write the master file.                                                         | `portfolio.yaml`                                                          |
| `/snapshot-portfolio`          | Pull today's prices, dividends, P&L; write a dated snapshot; update master with live fields only.                                                        | `snapshots/snapshot-portfolio-DD-MM-YYYY.yaml` + updates `portfolio.yaml` |
| `/ask-recommendation [TICKER]` | Per-ticker or whole-portfolio verdict. Action-first table + 2–3 sentence reasoning.                                                                      | `reports/recommendation-{ticker\|portfolio}-DD-MM-YYYY.md`                |
| `/portfolio-analysis`          | Top-to-bottom monthly review: profile, drift vs mandate, SELL/HOLD/ADD/TRIM/WATCH per name, rebalancing plan, 3–5 new buy candidates, dividend calendar. | `reports/portfolio-analysis-DD-MM-YYYY.md`                                |
| `/market-analysis [TICKER]`    | Forward-looking: macro, sector rotation, foreign flow signals. Surfaces uptrend candidates with entry zone / target / stop / horizon.                    | `reports/market-analysis-{ticker\|all}-DD-MM-YYYY.md`                     |
| `/screener [SECTOR\|ALL]`      | Sector-scoped best-in-class. Hard 4-gate filter: best financials, best outlook, dividend ≥4%, fair valuation. Top 5 per sector, top 10 across ALL.       | `reports/screener-{KEY}-DD-MM-YYYY.md`                                    |

## How it's wired

Each slash command lives in `.claude/commands/` and reads one or more skills from `.claude/skills/`.
Skills are the reusable expertise:

| Skill               | Role                                                                                                                                    |
|---------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| `ihsg-market-data`  | Fetches IDX prices, fundamentals, foreign flow, macro from free public sources (Yahoo, Stockbit, IDX, IDNFinancials).                   |
| `portfolio-analyst` | The 6-dimension scoring framework (fundamentals, valuation, technical, flow, catalyst, position-context) that produces action verdicts. |
| `ihsg-screener`     | Filters and ranks IHSG universe for new buy candidates fitting the moderate-growth + dividend mandate.                                  |
| `position-sizing`   | Turns a verdict into a specific lot count, respecting the 15% / 30% / cash-buffer rules.                                                |
| `dividend-tracker`  | Cum/ex dates, sustainability scoring, FY income projection, capture-trade evaluation.                                                   |

Project conventions live in [`CLAUDE.md`](CLAUDE.md). It's the first file Claude reads on every
session.

## File layout

```
tuwuh/
├── CLAUDE.md
├── README.md                       (you are here)
├── portfolio.template.yaml         (schema reference)
├── portfolio.yaml                  (your master — created by /init-portfolio)
├── snapshots/                      (dated snapshots, one per /snapshot-portfolio run)
├── reports/                        (recommendation, portfolio, market analyses)
└── .claude/
    ├── commands/                   (the 6 slash commands)
    └── skills/                     (the 5 supporting skills)
```

## /screener sector keys

| ARG key                  | IDX index  | Coverage                                                      |
|--------------------------|------------|---------------------------------------------------------------|
| `ENERGY`                 | IDXENERGY  | Oil & gas, coal mining, energy services                       |
| `RAW_MATERIAL`           | IDXBASIC   | Metals, chemicals, cement, paper                              |
| `CONSUMER_NON_CYCLICALS` | IDXNONCYC  | Food, beverages, tobacco, household staples                   |
| `CONSUMER_CYCLICALS`     | IDXCYCLIC  | Retail, automotive, apparel, leisure                          |
| `HEALTH`                 | IDXHEALTH  | Pharmaceuticals, hospitals, equipment                         |
| `FINANCE`                | IDXFINANCE | Banks, insurance, multifinance, securities                    |
| `PROPERTY`               | IDXPROPERT | Property developers, construction property                    |
| `INFRASTRUCTURE`         | IDXINFRA   | Telecom, utilities, toll roads, ports, airports, construction |
| `TRANSPORTATION`         | IDXTRANS   | Logistics, shipping, airlines, trucking                       |
| `INDUSTRIALS`            | IDXINDUST  | Manufacturing, machinery, capital goods, defense              |
| `TECHNOLOGY`             | IDXTECHNO  | Software, internet, IT services, data centers                 |
| `ALL` (or empty)         | (all 11)   | Top 10 across union, max 2 per sector for diversification     |

**The 4 hard gates** every screener name must pass:

1. **Best financials**: ROE 5y > 15%, profit positive 5/5y, FCF positive 4/5y, D/E < 1.0 (banks use
   NPL/CAR instead).
2. **Best outlook**: at least one concrete catalyst in next 12m + consensus FY EPS growth > 0%.
3. **Dividend ≥ 4%**: trailing yield ≥ 4%, 5y unbroken, payout 30–70%.
4. **Fair valuation**: PE ≤ 5y own average, PBV ≤ 5y own average, not within 5% of 52w high.

If fewer than 5 names pass in a sector, the screener returns fewer — quality over quantity.

## Output style

Action-first. Every recommendation opens with a table —
`Ticker | Action | Target | Stop | Size | Conviction` — and 2–3 sentence reasoning underneath. No
walls of caveats.

## Data sources

**Local (canonical universe):**

- `ihsg-stock-list.csv` — 957 IHSG tickers with `Code`, `Company Name`, `Record Date`, `Shares`,
  `Sector`. Used for ticker validation, sector lookup, and `/screener` constituent listing.

**Remote (free, public):**

- Yahoo Finance (`{TICKER}.JK`) — price, ratios, dividends
- Stockbit (`stockbit.com/symbol/{ticker}`) — corporate actions, news
- IDNFinancials — filings and statements
- IDX (`idx.co.id`) — daily statistics, foreign flow
- News: Kontan, Bisnis Indonesia, CNBC Indonesia, Katadata
- Macro: Bank Indonesia (BI rate), BPS, Yahoo for USD/IDR and commodities

If a fetch fails, the system says so — never invents prices.

## Conventions

- Prices in IDR with Indonesian style: `Rp 8.450` (dot thousands separator).
- 1 lot = 100 shares (IDX standard).
- Dates in `DD-MM-YYYY`.
- Stop-loss default = -10% from avg cost; override per-position in `portfolio.yaml`.
- Position caps: ≤15% single name, ≤30% sector, ≥5% cash buffer.

## Disclaimer

This workspace produces AI-assisted analysis, not financial advice. Always verify with your own due
diligence and your licensed advisor.
