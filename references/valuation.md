# Valuation

How a VC fund values its investments for LP reporting and the accounts.

## The basic rule: last round of financing

Share price of the last round × number of shares held = value of the investment.

About 90% of valuations follow this. It is the most robust yardstick a VC fund has, and LPs trust it.

## IPEV

- The IPEV Valuation Guidelines are endorsed by most VC associations (Invest Europe, NVCA and others) and are referenced in most LPAs, directly or through a phrase like "reporting in a format endorsed by Invest Europe". In practice that means following IPEV.
- Read them like law: precise wording, many edge cases thought through.
- Since the 2018 edition, IPEV says the price of a recent investment should not be the default technique and asks for "calibration": tying the value to KPIs and updating it as KPIs change.
- **Debatable.** FundCFO's view: follow IPEV on everything else, but keep the last round as the default. Few funds actually calibrate, calibration invites lofty values, and LPs value robust numbers. Don't confuse calibration with writing down on bad news; that was always required.

## Writing down

- Bad news (CEO leaves, fundraising fails, business off plan): discount the last round, or even cost, in clear steps such as 50%, 75%, 90%. Ask what will realistically flow back to the fund.
- Go to zero only on liquidation or insolvency. If things look bad, keep a low value. A company falling from 3x to zero in one quarter surprises LPs; a step down first signals it.
- No reporting from the company is not by itself a reason to write down. Last round within 12 months: no special concern. Older: take a closer look (investment manager, news). **Debatable**: some funds are more conservative here.
- Write-downs are visible to LPs and can leak back to the company, its team, customers and co-investors. Decide whether to explain or say nothing; don't signal lack of confidence while the company fights for survival. The company matters more than the report.

## Writing up

- **Debatable.** FundCFO's view: never go above the last round. KPI-based write-ups often don't materialise in the next round, and once LPs see them, they trust every number less, TVPI included. Most funds (roughly 80%) don't write up.
- Counter-argument: secondary sales of LP interests may price off NAV. Rare, and buyers do their own assessment.

## Loans

- Convertible loans: nominal value plus interest, even with a conversion discount. Reflect the uplift when conversion actually happens.
- Same discounts as the equity if the company does badly.

## Dilution

The company's valuation can rise 10x while the fund's stake rises only 4x, because new money, not a higher share price, drives the headline number. Investment teams quote the post-money from the press release; the report won't match it. To explain, lay out:

- total shares, pre and post round
- the fund's shares, pre and post
- share price at the last and the new round
- company valuation
- value of the fund's stake

## Share classes and waterfalls

- Up rounds only: ignore the liquidation waterfall. Pro rata pays everyone more than the preferences would.
- Down round, or a discount below the last round: model the waterfall to see what the fund would receive on exit or liquidation. Build it from your reading of the documents, then confirm it with the investment manager, and if needed the company's lawyers. Preference wording, and the legal structure behind it, varies a lot.
- Using a senior series' price for a junior series is acceptable: assume an exit where both get the same payout. Option-style pricing of each class isn't feasible.

## Special cases

The rules above work about 99% of the time. Look again when:

- options or warrants exist: use fully diluted share counts
- liquidation preferences are 2x or more, or the waterfall is complex: a waterfall is needed even in up rounds
- the company is close to an IPO: no inside information in LP reports
- the round was strategic or angel-led: its price may not be indicative

## Accounts

- IFRS: IFRS 13 fair value, level 3 inputs. Following this page is consistent with IFRS. IPEV is a separate standard that happens to be aligned; auditors check IFRS, and IPEV too where the LPA requires it.
- Local GAAP that caps investments at cost (German GAAP, for example): track both values. See `accounting.md`.

## Valuation policy

LPs, mostly in due diligence, may ask for one. The quick answer is "we follow IPEV". If more is needed, write a short policy covering the points above.
