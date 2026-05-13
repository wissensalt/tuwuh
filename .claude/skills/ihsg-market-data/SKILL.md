---
name: ihsg-market-data
description: Fetch live and historical IDX/IHSG market data — prices, fundamentals, foreign flow, macro — from free public sources. Use whenever any command needs a quote, financial ratio, dividend history, foreign net flow, broker summary, IHSG level, BI rate, USD/IDR, or commodity print.
---

# ihsg-market-data skill

Centralizes how Claude fetches Indonesian market data. Always prefer free public sources via
`WebFetch` / `WebSearch`.

## Local IHSG universe — `ihsg-stock-list.csv`

The repo root contains **`ihsg-stock-list.csv`** — the canonical IHSG ticker list (957 names) with
sector labels. **Use it first** for:

- **Ticker validation**: if a user-supplied ticker isn't in the CSV's `Code` column, flag it as *"
  not in local IHSG list — verify ticker / may be newly listed"*. Do not silently proceed.
- **Sector lookup**: read `Sector` directly from the CSV instead of inferring or web-fetching it.
- **Company name**: read `Company Name` to display alongside the ticker in output tables.
- **Shares outstanding**: `Shares` column (Indonesian thousands-separator: `123.275.050.000`); parse
  with `int(s.replace('.', ''))`.

Schema:

| Column         | Example                  | Notes                                |
|----------------|--------------------------|--------------------------------------|
| `Code`         | `BBCA`                   | 4-letter IDX ticker                  |
| `Company Name` | `Bank Central Asia Tbk.` | Display name                         |
| `Record Date`  | `31 Mei 2000`            | IDX listing date (Indonesian months) |
| `Shares`       | `123.275.050.000`        | Total shares outstanding             |
| `Sector`       | `FINANCE`                | IDX-IC sector label                  |

Delimiter: `;`   Encoding: UTF-8 with BOM.

Quick CLI lookup:

```bash
# Verify a ticker exists
awk -F';' -v t="BBCA" 'NR>1 && $1==t {print $1, $2, $5}' ihsg-stock-list.csv

# Sector of a ticker
awk -F';' -v t="BBCA" 'NR>1 && $1==t {print $5}' ihsg-stock-list.csv
```

## Ticker convention

- IDX tickers are 4 letters: `BBCA`, `TLKM`, `ASII`.
- For Yahoo Finance the suffix is `.JK` → `BBCA.JK`.
- For Stockbit URL the lowercase ticker is used → `stockbit.com/symbol/bbca`.

## Primary data sources (in fallback order)

### Price / chart / basic fundamentals

1. `https://finance.yahoo.com/quote/{TICKER}.JK` — last price, day change, 52w range, dividend yield
   trailing, PE, market cap.
2. `https://finance.yahoo.com/quote/{TICKER}.JK/key-statistics` — PBV, ROE, payout ratio.
3. `https://finance.yahoo.com/quote/{TICKER}.JK/history` — historical close, dividend events.
4. `https://www.stockbit.com/symbol/{ticker}` — Indonesian-language summary, dividend history, news
   flow.
5. `https://www.idnfinancials.com/{ticker}` — company filings, financial statements.

### Foreign flow / broker tape

- Stockbit pages and IDX daily statistics PDFs at `https://www.idx.co.id/`.
- `https://www.idx.co.id/en/market-data/trading-data/regular-market-statistic/`
- News aggregators often print top foreign buyers/sellers: kontan.co.id, bisnis.com,
  cnbcindonesia.com.

### Sector / index

- IHSG: Yahoo symbol `^JKSE`.
- LQ45: Yahoo `^JKLQ45`.
- IDX sector indices: search "IDX{sector}".

### Macro

- BI rate: `https://www.bi.go.id/en/statistik/indikator/bi-rate.aspx`
- USD/IDR: Yahoo `IDR=X` or `USDIDR=X`.
- Brent: `BZ=F`. CPO (Bursa Malaysia): `KPO=F` or `FCPO`. Coal Newcastle: search "Newcastle coal
  price". Nickel LME.
- BPS macro stats: `https://www.bps.go.id/`.

### News

- `kontan.co.id`, `bisnis.com`, `cnbcindonesia.com`, `katadata.co.id`, `idnfinancials.com`. Use
  `WebSearch` with `site:{domain} "{TICKER}"` for the last 14 days.

## Fields to extract per ticker

When asked for a "full quote", return:

```yaml
ticker: BBCA
name: Bank Central Asia
sector: Banks
last_price: 10250          # IDR
day_change_pct: 0.49
week_change_pct: 1.8
month_change_pct: 4.2
52w_high: 10800
52w_low: 8400
market_cap_idr: ...
volume_today: 45_200_000
avg_volume_20d: 50_100_000
pe_ttm: 23.1
pbv: 4.6
roe_pct: 22.5
dividend_yield_trailing_pct: 3.2
last_dividend:
  cum_date: "15-04-2026"
  ex_date: "16-04-2026"
  payment_date: "08-05-2026"
  per_share: 210
payout_ratio_pct: 55
foreign_net_5d_idr: 850_000_000_000
foreign_net_20d_idr: -2_100_000_000_000
top_brokers_buyer_5d: [ "RG", "BR", "KZ" ]
top_brokers_seller_5d: [ "YP", "PD" ]
ma20: 10100
ma50: 9850
ma200: 9400
rsi14: 58
notes: ""               # data quality / freshness flags
fetched_at: "12-05-2026 09:35 WIB"
source: [ "yahoo", "stockbit", "idx" ]
```

If a field can't be fetched, set it to `null` and add a one-line note in `notes`. Never invent
numbers.

## Number formatting

When presenting to the user, format with Indonesian convention: `Rp 8.450` (dot thousands
separator), not `Rp 8,450`. Internally store as integers IDR.

## Caching

If a fetch was already done within the same conversation for the same ticker on the same day, reuse
it rather than re-fetching.

## Rate-limit etiquette

Batch fetches: for `/snapshot-portfolio` with 12 holdings, parallelize WebFetch calls in groups of 4
to avoid hammering Yahoo. If a 429 / blocked response appears, switch to Stockbit/idnfinancials
fallback.

## Failure handling

- If three consecutive sources fail for a ticker, surface it in the chat with: *"Could not fetch
  {TICKER}; flagged in snapshot alerts."*
- For macro fetches that fail, fall back to "as of last known" stored value — and date it.
