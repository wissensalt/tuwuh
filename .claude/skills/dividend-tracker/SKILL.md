---
name: dividend-tracker
description: Track Indonesian dividend events — cum/ex/payment dates, per-share amounts, payout ratios, sustainability — and project FY income. Use in /snapshot-portfolio (capture new dividends) and /portfolio-analysis (optimization layer).
---

# dividend-tracker skill

Dividend optimization is a first-class mandate goal. This skill is the source of truth for anything
dividend-related.

## Key dates (Indonesian dividend lifecycle)

1. **Announcement (Pengumuman Dividen)** — RUPS approval, payment schedule announced.
2. **Cum date (Cum Dividen)** — last day to buy and still receive the dividend.
3. **Ex date (Ex Dividen)** — first day trading without the dividend; price typically drops by the
   dividend amount.
4. **Recording date** — registry cutoff.
5. **Payment date** — cash hits RDN.

Indonesian conventions: cum and ex dates are T+0 / T+1 since IDX moved to T+2 settlement (verify per
case). Many companies pay interim + final; some pay annual only.

## Fetching dividend events

Sources (in order):

1. `https://www.stockbit.com/symbol/{ticker}` → Corporate Actions tab
2. `https://www.idnfinancials.com/{ticker}` → Dividend history
3. Yahoo Finance `https://finance.yahoo.com/quote/{TICKER}.JK/history?filter=div`
4. IDX corporate action calendar: `https://www.idx.co.id/en/listed-companies/corporate-actions/`
5. News searches: `kontan.co.id "{TICKER}" dividen 2026`

For each event capture:

```yaml
ticker: TLKM
announcement_date: "30-04-2026"
cum_date: "22-05-2026"
ex_date: "23-05-2026"
recording_date: "26-05-2026"
payment_date: "12-06-2026"
per_share_idr: 130
type: "final"   # or "interim" / "special"
fy_total_per_share: 130  # if final, this should match user expectation
source_url: "..."
```

## Sustainability scoring

Per ticker, compute a 0–100 dividend-quality score:

- 5y unbroken payment → 30
- 5y per-share CAGR positive → 20
- Payout ratio in [30, 70]% → 20
- FCF coverage of dividend ≥ 1.2× → 15
- ROE > 12% (still earning room to pay) → 15

≥ 80 = high quality, 50–79 = adequate, < 50 = risk of cut.

## Cum-date capture trade evaluation

A "capture trade" buys before cum and sells after ex. Only worthwhile when:

- Per-share dividend ≥ 2% of price (otherwise round-trip cost eats it), AND
- Historical ex-date drop < per-share amount (i.e., the stock typically holds), AND
- No major event in the cum-to-payment window that could drop the stock further.

Always flag cum-date capture as **tactical**, not strategic. Default to "do not chase capture
trades" — they're for opportunistic capital, not core holdings.

## FY dividend income projection

For each holding in `portfolio.yaml`:

```
projected_fy_dividend = lots × 100 × expected_per_share_fy
```

Use:

- Last known final amount, OR
- Analyst consensus if available, OR
- 5y average per-share if no guidance.

Sum across portfolio → `projected_fy_dividend_total`. Compare to user's mandate target (e.g.,
dividend should contribute 3–5% to overall return).

## Output (in /portfolio-analysis or /snapshot-portfolio)

```
Dividend optimization layer

Upcoming events (next 60d):
┌────────┬──────────┬─────────┬─────────────┬──────────┬──────────┐
│ Ticker │ Cum date │ Ex date │ Per share   │ Yield ev │ Sustain  │
├────────┼──────────┼─────────┼─────────────┼──────────┼──────────┤
│ TLKM   │ 22-05    │ 23-05   │ Rp 130      │ 3.4%     │ 85/100   │
│ BBRI   │ 18-06    │ 19-06   │ Rp 145      │ 2.8%     │ 78/100   │
└────────┴──────────┴─────────┴─────────────┴──────────┴──────────┘

YTD dividend received: Rp X
Projected FY dividend: Rp Y (Z% of portfolio NAV)
Contribution to target return: Z pp of the 18% target
```

## Tax note

Indonesian dividend tax: 10% final (PPh Pasal 4(2)) for residents on dividends sourced from
Indonesia, but exempt if reinvested in instruments under PMK 18/2021. Net yield calculations: assume
10% deduction unless user states they qualify for exemption. Flag this on first projection in any
conversation.
