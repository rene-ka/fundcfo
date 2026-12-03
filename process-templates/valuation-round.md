---
name: valuation-round
description: Value every investment for the period, following the last-round principle and the fund's policy.
status: complete
---

# Valuation round

## When

Every reporting period, before the LP report. Annually, also write valuation memos for the audit.

## Inputs

- List of holdings: shares, instruments, cost
- Latest round per company: price per share, date, share classes
- News since last period: company updates, investment managers' input
- The fund's valuation policy, if any (handbook), and the LPA's valuation basis (`handbook/structure.md`)

## Steps

1. **New rounds**: revalue at the new round's price × shares held. Update the dilution table (shares pre/post, price, company valuation, fund's stake) for anything the team will question.
2. **Bad news** (CEO left, failed raise, off plan): discount in clear steps (50%, 75%, 90%) on the last round or on cost. Zero only on liquidation or insolvency.
3. **Last round older than 12 months**: take a closer look with the investment manager. No information alone isn't a reason to write down.
4. **Never above the last round** (**Debatable**) unless the fund's policy says otherwise.
5. **Loans**: nominal plus accrued interest; same discounts as equity if the company struggles.
6. **Down round or discount below last round**: model the liquidation waterfall; confirm the reading of the preferences with the investment manager.
7. **Special cases**: warrants or options (fully diluted), 2x+ preferences, pre-IPO (no inside information), strategic or angel rounds.
8. **Commentary**: decide per write-down whether to explain or say nothing, with the company's interest in mind.
9. **Annual**: optionally, a valuation memo per investment for the auditors.

## Output

Updated values in internal reporting, a short change list (company, old value, new value, reason), and memos at year end.

## Common pitfalls

- Using the press-release post-money instead of price per share × shares.
- Going from 3x to zero in one quarter. LPs dislike it: it suggests the GP knew and held the value anyway.
- Applying KPIs inconsistently across companies.

## Related

`valuation.md`, `audit.md`.
