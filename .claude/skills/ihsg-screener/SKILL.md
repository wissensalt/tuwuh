---
name: ihsg-screener
description: Surface IHSG stocks that fit the user's moderate-growth + dividend mandate. Reads ihsg-stock-list.csv as the canonical IHSG universe, then applies fundamental quality, valuation, dividend, foreign flow, and sector rotation filters. Knows the IDX-IC sector taxonomy and per-sector best-in-class logic. Use for /portfolio-analysis "new buy candidates", /market-analysis universe scan, and /screener sector-scoped runs.
---

# ihsg-screener skill

Generates a ranked shortlist of IHSG candidates that fit the user mandate (moderate growth +
dividend optimization). The user already owns 10–15 names; this skill helps discover the *next* best
names — either broadly (`/portfolio-analysis`, `/market-analysis`) or sector-scoped (`/screener`).

## Canonical universe — `ihsg-stock-list.csv`

The repo root contains **`ihsg-stock-list.csv`** — the full IHSG ticker list (957 names) with sector
labels. **Always read this file first** for any universe or sector lookup. Do not scrape the live
IDX index page unless the CSV is missing or stale.

CSV schema:

| Column         | Example                  | Notes                                                                   |
|----------------|--------------------------|-------------------------------------------------------------------------|
| `Code`         | `BBCA`                   | 4-letter IDX ticker                                                     |
| `Company Name` | `Bank Central Asia Tbk.` | Display name                                                            |
| `Record Date`  | `31 Mei 2000`            | IDX listing date (Indonesian month abbreviation)                        |
| `Shares`       | `123.275.050.000`        | Total shares outstanding (Indonesian style: `.` is thousands separator) |
| `Sector`       | `FINANCE`                | IDX-IC sector label (see mapping below)                                 |

- Delimiter: `;` (semicolon)
- Encoding: UTF-8 with BOM (use `encoding='utf-8-sig'` in Python; `awk` handles it transparently)

### ARG key → CSV `Sector` label mapping

The `/screener` command accepts the ARG keys below. Each maps to one or more raw `Sector` labels in
the CSV:

| `/screener` ARG              | CSV `Sector` value(s)                                |
|------------------------------|------------------------------------------------------|
| `ENERGY`                     | `ENERGY`                                             |
| `RAW_MATERIAL`               | `RAW MATERIAL`  (note: space, not underscore in CSV) |
| `PRIMARY_CONSUMER_GOODS`     | `CONSUMER_NON_CYCLICALS`                             |
| `NON_PRIMARY_CONSUMER_GOODS` | `CONSUMER_CYCLICALS`                                 |
| `HEALTH`                     | `HEALTH`                                             |
| `FINANCE`                    | `FINANCE`                                            |
| `PROPERTY`                   | `PROPERTY`                                           |
| `INFRASTRUCTURE`             | `INFRASTRUCTURE`                                     |
| `TRANSPORTATION`             | `TRANSPORTATION`                                     |
| `INDUSTRIALS`                | `INDUSTRIALS`                                        |
| `TECHNOLOGY`                 | `TECHNOLOGY`                                         |
| `ALL`                        | (all 11 above)                                       |

### Standard one-liner to list constituents of a sector

```bash
awk -F';' 'NR>1 && $5=="FINANCE" {print $1 "\t" $2}' ihsg-stock-list.csv
```

Python equivalent (preferred when you also need shares-outstanding):

```python
import csv
ARG_TO_LABEL = {
    'ENERGY':'ENERGY','RAW_MATERIAL':'RAW MATERIAL',
    'PRIMARY_CONSUMER_GOODS':'CONSUMER_NON_CYCLICALS',
    'NON_PRIMARY_CONSUMER_GOODS':'CONSUMER_CYCLICALS',
    'HEALTH':'HEALTH','FINANCE':'FINANCE','PROPERTY':'PROPERTY',
    'INFRASTRUCTURE':'INFRASTRUCTURE','TRANSPORTATION':'TRANSPORTATION',
    'INDUSTRIALS':'INDUSTRIALS','TECHNOLOGY':'TECHNOLOGY',
}
def constituents(arg_key):
    if arg_key == 'ALL':
        wanted = set(ARG_TO_LABEL.values())
    else:
        wanted = {ARG_TO_LABEL[arg_key]}
    with open('ihsg-stock-list.csv', encoding='utf-8-sig') as f:
        for row in csv.DictReader(f, delimiter=';'):
            if row['Sector'] in wanted:
                yield row['Code'], row['Company Name'], int(row['Shares'].replace('.', ''))
```

### CSV freshness

If the CSV's last modified date is > 90 days old, flag it to the user with: *"`ihsg-stock-list.csv`
is N days old; new IPOs since may be missed. Consider refreshing."* Do not block the screener — just
inform.

## Universe filters (hard gates — every screener pass)

After loading the CSV constituents, apply these liquidity/quality gates:

1. Average daily traded value (20d) ≥ Rp 5 bn — liquidity.
2. Free float ≥ 20%.
3. No suspended status, no UMA tag in last 30 days.
4. Profitable trailing 12m (positive net income).

For `/screener`, also dedupe against `portfolio.yaml` but **annotate** owned names as `OWNED Nlots`,
don't drop them.

## /screener four-gate hard filter (best-in-class)

A name only appears in the `/screener` output if it passes ALL four:

### Gate 1 — Best financials in sector

General industries:

- ROE 5y average > 15%, AND
- Net profit positive 5 of last 5 years, AND
- FCF positive ≥ 4 of last 5 years, AND
- Debt/Equity < 1.0 (or net cash position).

Banks (FINANCE sector overrides D/E with banking-specific ratios):

- ROE 5y average > 13%, AND
- NPL gross < 3.0%, AND
- CAR (Tier 1) > 18%, AND
- Cost-to-income < 50%.

Insurance / Multifinance (FINANCE sector specialized):

- Combined ratio < 95% (insurance) or NIM > 8% (multifinance)
- Leverage acceptable per sub-sector norms.

REITs/Property: use NAV discount and rental yield in place of FCF.

### Gate 2 — Best outlook

- At least one concrete forward catalyst in next 12 months (regulatory tailwind, new capacity
  online, M&A pipeline, sector macro tailwind, earnings revision upward), AND
- Consensus FY+1 EPS growth > 0%, AND
- No deteriorating sub-sector trend (e.g., commodity in structural decline, regulatory crackdown
  looming).

Document the catalyst with a date or quantitative milestone.

### Gate 3 — Dividend ≥ 4%

- Trailing 12m dividend yield ≥ 4.0% (after estimated 10% PPh 4(2) deduction note from
  `dividend-tracker`), AND
- 5y unbroken dividend payment, AND
- Payout ratio in [30%, 70%] (sustainable), AND
- Per-share dividend not declining 5y (flat OK, growing better).

### Gate 4 — Fair valuation

- PE TTM ≤ 5y own average, AND
- PBV ≤ 5y own average, AND
- Not within 5% of 52w high (unless there is an explicit breakout-with-catalyst justification
  documented), AND
- For commodities/cyclicals, use EV/EBITDA ≤ 5y own average instead of PE.

## Scoring (within passers, for ranking only)

After hard gates, rank passers using the scoring blocks below. Use the score only to order the top-N
within a sector or across the union.

### Quality block (max 30 pts)

- ROE 5y avg > 18% → +10 (15-18% → +6)
- Net profit positive 5/5 years → +10
- D/E < 0.5 or net cash → +5 (banks: CAR > 22% → +5)
- FCF positive 5/5 years → +5

### Value block (max 25 pts)

- PE < (5y avg × 0.85) → +8 (PE < 5y avg → +4)
- PBV < (5y avg × 0.85) → +7 (PBV < 5y avg → +4)
- EV/EBITDA bottom-quartile vs sector → +5
- Trading at > 20% discount to consensus target → +5

### Dividend block (max 25 pts) — mandate-critical

- Trailing yield ≥ 5% → +10 (4–5% → +6)
- 5y unbroken dividend → +8
- Payout ratio 30–70% → +5
- DPS 5y CAGR > 5% → +2

### Flow & momentum block (max 20 pts)

- Foreign net buy 20d positive → +8
- Volume 5d / volume 60d > 1.3x → +4
- Above MA50 AND MA200 → +5
- RSI14 between 40–65 → +3

Total max = 100.

## Sector rotation overlay

Apply a multiplier based on the prevailing macro state when ranking (used in `/portfolio-analysis`
and `/market-analysis`; informational only in `/screener` since gates are hard):

| Macro state                | Tailwind sectors (×1.10)                  | Headwind sectors (×0.90)          |
|----------------------------|-------------------------------------------|-----------------------------------|
| BI cutting, IDR stable     | Banks, Property, Non-Primary Consumer     | —                                 |
| BI hiking, IDR weak        | Energy, Raw Material (USD revenue), CPO   | Property, Non-Primary Consumer    |
| Commodity rally            | Energy, Raw Material                      | Primary Consumer (margin squeeze) |
| Risk-off / foreign selling | Primary Consumer, Telco/Infra, Healthcare | High-beta cyclicals               |
| AI / digital tailwind      | Technology, Data Centers, Telco           | —                                 |

## Output blocks

For each shortlisted ticker output (full detail used by `/screener`; summarized variants used
elsewhere):

```
{TICKER} — {Company Name from CSV} — Sector — Score N/100 — Owned: Yes/No

GATES (all must pass for /screener)
  Gate 1 financials : PASS  ROE 5y 17.2%, NPL 2.3%, CAR 21%, FCF +5/5
  Gate 2 outlook    : PASS  Catalyst: BI-rate cut 1H 2026; consensus FY EPS +13%
  Gate 3 dividend   : PASS  Trailing yield 5.1%, 9y unbroken, payout 55%
  Gate 4 valuation  : PASS  PE 8.4 vs 5y avg 10.2; PBV 1.2 vs 5y avg 1.5

SCORING
  Quality      : 28/30
  Value        : 19/25
  Dividend     : 22/25
  Flow/momentum: 16/20
  Rotation tag : Banks (current: BI-cut narrative — tailwind)

ENTRY/EXIT
  Price now    : Rp 5.450
  Entry zone   : Rp 5.200–5.400
  Target       : Rp 6.400 (+18% + 5% div ≈ 23%)
  Stop         : Rp 4.900
  Catalyst date: BI-MPC 18-Jun-2026
```

## Anti-FOMO and quality guardrails

- Never include a name solely because "it's moving" — momentum alone never passes a gate.
- If fewer than the target count of names pass in a sector, **return fewer** (do not pad). Say so
  explicitly.
- Avoid names within 5% of 52w high unless Gate 2 cites a breakout-with-catalyst.
- For `/screener ALL`, enforce max 2 names per sector in the final top 10 — diversification
  preserved.
- Always show "honorable mentions" — passers of 3 of 4 gates — separately, marked clearly as
  not-recommended.
- Universe of constituents comes from `ihsg-stock-list.csv`. If a ticker the user mentions is not in
  the CSV, flag it as "not in local IHSG list — verify ticker / may be newly listed".
