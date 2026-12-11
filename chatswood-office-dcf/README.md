# 12 Help Street, Chatswood: office acquisition DCF

**Indicative price: A$81.5m.** This comes from a 10-year monthly discounted cash flow on the whole building: 32 office suites, ground-floor retail and the car park.

This was a five-person group information memorandum.

**My parts:**
- I built the Levels 1 to 3 DCF in this workbook.
- I wrote the sensitivity and scenario analysis that tested the headline price.
- I presented the valuation method.

The other levels were valued by teammates using the same assumptions.

## The model

[Chatswood_Office_DCF_Levels_1-3.xlsx](Chatswood_Office_DCF_Levels_1-3.xlsx) has 9,488 formulas and recalculates with zero errors.

- **Assumptions:** every input is tagged VERIFIED (cited source), JUDGEMENT or DERIVED. Blue cells are inputs and black cells are formulas.
- **Tenancy:** current leases from the NSW title search and leasing agents, with expiry dates and options.
- **DCF:** 120 monthly periods covering net rent, outgoings, downtime, renewal probabilities, incentives, leasing fees, capex and an exit at a terminal yield.
- **Summary:** value by level, a terminal value check, year-1 cash yield, and a cap-rate cross-check.

Key assumptions (Chatswood secondary office market, November 2026):

| Input | Base | Source |
| --- | --- | --- |
| Market net rent | $588.50/sqm | Midpoint of Knight Frank secondary ($530) and prime ($647) |
| Exit yield | 8.5% | Knight Frank secondary range 8.0 to 9.0% |
| Discount rate | 11.0% | Exit yield + 2.5% long-run rental growth |
| Risk-free rate | 5.15% | 10-year Commonwealth bond |
| Downtime / renewal probability | 6 months / 60% | Judgement |
| Incentive / leasing fee | 42.5% / 13% | Knight Frank, agents |

The 8.5% yield was built up from the risk-free rate plus a 3.35% risk premium:

| Risk | Premium |
| --- | --- |
| Building | 0.90% |
| Leasing | 0.70% |
| Sector | 0.40% |
| Market | 0.40% |
| Asset location | 0.35% |
| Tenant | 0.35% |
| Market location | 0.25% |

## Sensitivity and scenario analysis

| Scenario (25/50/25 weights) | Value |
| --- | --- |
| Pessimistic | $60.1m |
| Base | $81.45m |
| Optimistic | $100.3m |
| Probability-weighted | $80.8m |

- **The downside is bigger than the upside.** Value falls 26% in the bad case but rises only 23% in the good case. Lower rent, longer downtime and higher capex all hit the same cash flows.
- **Rent and exit yield dominate.** Each moves value by about 7 to 8%. Leasing assumptions move it only 1 to 3%. That is because 56% of the value is the sale in year 10.
- **Break-even points:** a 79 bp rise in the exit yield, or 12% lower rent, takes 10% off the value.
- **Market risk beats tenant risk.** UGL handing back its two floors costs 2.9%. A 100 bp rate rise passed into yields costs 12.3%.
- **Overpaying has a cost.** Matching a competitor who bids 50 bp sharper lowers the buyer's IRR from 11.0% to 10.0%.

The DCF is deliberately below the cap-rate value (about $107m) and the sales comparison value ($99.9m). Both of those assume the building is fully let with no re-leasing costs, which isn't true of a building with 12% vacancy and short leases.
