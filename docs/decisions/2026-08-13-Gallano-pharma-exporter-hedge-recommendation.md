# FX Hedging - EUR 8,000,000 Receivable Due in 1 Year

**Created by:** Clarence Gallano  
**Updated by:** Clarence Gallano  
**Date Created:** 08/13/2026  
**Date Updated:** 08/13/2026  
**Version:** 0.0
**LLM Used:** Claude Sonnet 5

---

A. Exposure Summary

The company holds a EUR 8,000,000 receivable from a pharmaceutical customer, settling in 365 days. The exposure is a straightforward depreciation risk: if EUR weakens against the dollar between now and settlement, realized USD proceeds fall short of the value booked at the time of sale. Live market data as of August 7, 2026 puts spot at $1.15616/EUR, with a 12-month forward at $1.16921/EUR — a forward premium reflecting the roughly 115-basis-point gap between USD and EUR money-market rates (4.03% vs. 2.884%). This memo compares four responses to that exposure — no hedge, forward, money-market replication, and a protective put — and recommends one.

B. Hedge Outcomes

At today's spot, an unhedged position settles at $9,249,280. Every active hedge below is benchmarked against that baseline.

No hedge: $9,249,280 proceeds at baseline. No certainty — full exposure. $0 cost.
Forward: $9,353,680 proceeds at baseline. Full certainty — locked. $0 cost (no premium).
Money market: $9,353,696 proceeds at baseline. Full certainty — locked. $0 net cost (borrow/invest).
Option (put): $9,099,396 floor. Floor only — upside stays open. $144,000 premium.

Forward and money-market hedges are, as expected, economically identical — they price out to within $16 of each other on a $9.35 million position, confirming covered interest-rate parity holds in the quoted rates and that no arbitrage is being left on the table by choosing one over the other. Both lock in $9,353,680, which is $104,400 more than today's spot value — a function of the EUR forward premium, not a forecast. The put floors our downside at $9,099,396 (spot proceeds net of the $144,000 premium, future-valued), but that floor sits $254,284 below the forward-locked amount. The put only outperforms the forward if EUR appreciates more than roughly 2.75% above today's spot by settlement.

C. Sensitivity Interpretation

At −5% (EUR weak): no hedge $8,786,816, forward/MM $9,353,680, put $9,099,396 — forward wins.
At −1%: no hedge $9,156,787, forward/MM $9,353,680, put $9,099,396 — forward wins.
At 0% (spot today): no hedge $9,249,280, forward/MM $9,353,680, put $9,099,396 — forward wins.
At +2% (crossover zone): no hedge $9,434,266, forward/MM $9,353,680, put $9,284,382 — forward still best active hedge.
At +5% (EUR strong): no hedge $9,711,744, forward/MM $9,353,680, put $9,561,860 — put becomes the best active hedge.

Three behaviors define the trade-off. Under depreciation (left side of the grid), no hedge is strictly worse than every active strategy, and the forward is strictly better than the put — the put's floor sits below the forward's locked rate at every depreciation scenario tested. Under moderate appreciation (roughly 0% to +2%), the forward still wins or ties, because it captures a rate above today's spot regardless of where EUR ends up. Only under stronger appreciation — EUR rallying more than about 2.75% above spot — does the put's uncapped upside overtake the forward, and even then, no hedge overtakes both by a wider margin, since remaining fully exposed captures the full rally with no premium drag. In short: the forward is the strategy that performs well across the range we consider most probable (flat-to-moderate moves), while the put is a bet on a EUR rally strong enough to earn back its premium — not a general-purpose hedge.

D. Recommendation

We recommend the forward hedge: sell EUR 8,000,000 forward at $1.16921/EUR for settlement in 365 days, locking in USD proceeds of $9,353,680.

The money-market hedge is a defensible, economically equivalent alternative if Treasury prefers to avoid derivative counterparty exposure or wants the transaction to sit on the balance sheet as a loan/deposit pair rather than an off-balance-sheet forward contract; the $16 pricing gap between the two is immaterial at this notional. We do not recommend leaving the position unhedged, nor do we recommend the put, given the company's stated objective of protecting realized USD value rather than speculating on EUR direction.

E. Executive Justification

Cash-flow stability: the forward removes the entire ±5% swing in the sensitivity grid — a $924,928 range between the worst and best no-hedge outcomes collapses to a single known number.

Budget certainty: Finance can book $9,353,680 in USD-denominated revenue today with no revision risk between now and settlement, simplifying quarterly guidance and covenant testing that reference this receivable.

Liquidity: the forward requires no upfront cash outlay, unlike the put's $144,000 premium — capital stays available for operating needs rather than being committed to optionality the company doesn't need for a hedging (as opposed to speculative) objective.

Optionality forgone: the explicit cost of choosing the forward over the put is capped upside — if EUR rallies more than ~2.75%, the company will have locked in less than it could have captured unhedged or via the put. Given the objective stated in the exposure summary is protecting value, not participating in a currency rally, this is the correct trade to make.

Premium cost avoided: by using the forward instead of the put, the company avoids paying $144,000 (future-valued to $149,884) for protection the forward provides for free.

Accounting implications (optional consideration): a forward designated as a cash-flow hedge under ASC 815 would let the company defer mark-to-market volatility through OCI rather than earnings; this designation decision sits with Controllership and is outside the scope of this memo's quantitative recommendation.

Prepared from live market data accessed August 7, 2026 (see Inputs tab, FIN 321 - Chapter 8 Transaction Hedging_2026_Gallano.xlsx, for full sourcing and access timestamps).
