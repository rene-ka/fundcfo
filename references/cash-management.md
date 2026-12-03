# Cash management

Cash and tax are the two areas where a mistake can be existential and often can't be fixed. Go slow here.

## Two buckets

- **GP / management company cash**: management fees owned by the team. Small sums relative to the fund; how it's handled is the team's business.
- **Fund cash**: LP money held in trust before it's invested. Large sums at times. Fiduciary duty applies, and LPs care deeply. Focus here.

## Choosing a bank

For the ManCo it matters less: the fund's bank, or one that works well with the ManCo's accountant. For the fund, judge banks on:

1. **Onboarding.** KYC for a fund is tricky. Pick a team that has onboarded funds before; a general business desk can turn it into a nightmare.
2. **Operations.** Access, setting up wires, flexible signing rights, and whether the administrator can connect its systems. Don't expect a modern app; expect it to be workable.
3. **FX rates.** Commercially the most important factor. Account fees are pennies by comparison.
4. **Deposit rates.** Irrelevant when rates are near zero, not now. In the US, sweep schemes that earn daily interest are common; less so in the euro area.
5. **Credibility.** Since the SVB collapse, consider the bank's soundness too, and whether to spread cash across banks.

Ask the administrator which bank it recommends; it works with the bank most. Which bank has a good reputation with funds depends on the jurisdiction.

## Liquidity at fund level

LPs usually need about two weeks' notice for a capital call; deals become payable soon after signing, and signing is never certain until it happens. How to size and time calls: `capital-call-planning.md`.

GP-level liquidity is easy to forecast from the ManCo budget (see `manco.md`).

## Capital call bridge lines

A bank credit line lets the fund pay deals before calling capital; capital is called later to repay it. Duration is typically capped at 6–12 months.

**Debatable.** FundCFO's view: be sceptical.

- The stated benefit is operational: fewer capital calls.
- In practice the line boosts net IRR, and LPs pay the interest. ILPA and many large LPs therefore want IRR reported with and without the line.
- Setting one up is heavy: bank due diligence on all LPs, long contracts, covenants to monitor. Arguably more work than more frequent calls.
- LP money is "free"; LPs who want leverage can borrow themselves.

## FX

- The biggest cost in cash management. A bank margin of 0.3% on $10m is $30k.
- Rough guide for major pairs like EUR/USD: accepting the bank's rate without asking can mean 40–50 basis points; asking gets 15–20; pushing gets close to 10; single digits are rare.
- You can't see the margin directly, but competing quotes work. Banks negotiate once they know they're competing; asking for a quote instead of giving an instruction often already helps.
- **Debatable.** FundCFO's view: agree a good margin with one preferred bank or FX broker and use it every time, rather than shopping each deal. Smoother, and over time no worse.
- Process: `fx-conversion.md`. Hedging: `fx-hedging.md`.

## Fraud

See `payment-security.md`.
