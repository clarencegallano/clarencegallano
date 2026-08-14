## Part 1 — LLM Computation

Full unedited output is reproduced in Appendix A. In summary, the LLM computed all four receivable-side strategies (no hedge, forward, money-market, put) across the ±5% / 1% sensitivity grid from the live Stage 4 inputs, confirmed covered interest-rate parity held between the forward and money-market hedges ($15.75 gap, 0.00017%), and recommended the forward hedge on the grounds that it dominates the no-hedge and put outcomes across the range of most probable outcomes (flat-to-moderate EUR moves) and captures a forward premium over spot at zero cost.

## Part 2 — Comparison & Hand Verification

### Comparison table: LLM result vs. workbook result

All figures in USD. Three `S_T` points across the ±5% grid.

| Strategy | S_T = 1.098352 (−5%) | S_T = 1.15616 (0%, baseline) | S_T = 1.213968 (+5%) | Match? |
|---|---:|---:|---:|:---:|
| **No hedge** — LLM | 8,786,816.00 | 9,249,280.00 | 9,711,744.00 | ✅ |
| **No hedge** — Workbook | 8,786,816.00 | 9,249,280.00 | 9,711,744.00 | |
| **Forward** — LLM | 9,353,680.00 | 9,353,680.00 | 9,353,680.00 | ✅ |
| **Forward** — Workbook | 9,353,680.00 | 9,353,680.00 | 9,353,680.00 | |
| **Money market** — LLM | 9,353,695.75 | 9,353,695.75 | 9,353,695.75 | ✅ |
| **Money market** — Workbook | 9,353,695.75 | 9,353,695.75 | 9,353,695.75 | |
| **Put (receivable)** — LLM | 9,099,396.20 | 9,099,396.20 | 9,561,860.20 | ✅ |
| **Put (receivable)** — Workbook | 9,099,396.20 | 9,099,396.20 | 9,561,860.20 | |
| **Call (payable mirror)** — LLM | 8,932,536.36 | 9,395,000.36 | 9,395,000.36 | ✅ |
| **Call (payable mirror)** — Workbook | 8,932,536.36 | 9,395,000.36 | 9,395,000.36 | |

### Discrepancies found: none, numerically. Two things flagged and diagnosed:

1. **Spec ambiguity — tie-break rule at near-parity points is undefined.** Forward and money-market proceeds sit $15.75 apart (9,353,680.00 vs. 9,353,695.75) purely from `F0_in` being rounded to 5 decimals when it was CIP-derived, while `USD_MM` carries the unrounded rate math through. §5's pseudocode for the "Overall Winner" / "Best Active Hedge" columns (`ARGMAX`) never says what to do when two strategies are economically identical but numerically unequal by a rounding artifact. The workbook's `INDEX/MATCH` mechanically resolves every near-tie to "Money Market" (rows n = −5 through n = 1); the LLM's prose glossed this as "Fwd/MM" without picking a winner. Neither is wrong. **Diagnosis: spec ambiguity, not an LLM or workbook error.**

2. **Scope gap in the original LLM answer, not an error in it.** The first computation prompt only priced no-hedge/forward/MM/put — it never touched the call/payable mirror, because the Problem Statement (spec §1) frames this engagement as a receivable. The workbook builds the call tab anyway, per spec §2.1/§3, to document the payable mirror for reusability. Call values were computed and reconciled during Part 2 review; they tie to the workbook exactly. **Diagnosis: underspecified scope in the original prompt, not a computation error.**

### Hand-verification table

Recomputed independently, calculator-style, using only named-range notation and arithmetic.

**1. Forward hedge proceeds**

`USD_FWD = FC_AMT × F0_in`

8,000,000 × 1.16921
= 8,000,000 × 1 + 8,000,000 × 0.16921
= 8,000,000 + 1,353,680
= 9,353,680.00

**2. Money-market hedge (all three steps)**

Step 1 — accumulation factor and FC borrowed today:

DF_FC = 1 + R_FC × T_DAYS / BASIS
= 1 + 0.02884 × (365 / 360)
= 1 + 0.02884 × 1.013889
= 1 + 0.029241
= 1.029241

FC borrowed today = FC_AMT / DF_FC
= 8,000,000 / 1.029241
≈ 7,772,721.31

Step 2 — convert to USD at spot:

USD received today = 7,772,721.31 × S0_in
= 7,772,721.31 × 1.15616
≈ 8,986,509.47

Step 3 — invest to maturity:

DF_USD = 1 + R_USD × T_DAYS / BASIS
= 1 + 0.0403 × 1.013889
= 1 + 0.040860
= 1.040860

USD_MM = 8,986,509.47 × 1.040860
≈ 9,353,695.75

Parity check: `|9,353,695.75 − 9,353,680.00| = 15.75`, which is `0.00017%` of `USD_FWD` — well inside the spec's 0.05% tolerance. **PASS.**

**3. Option (put) floor, net of premium, at S_T = S0_in (baseline, at-the-money)**

FV_PREM_PUT = −PREM_PUT × FC_AMT × DF_USD
= −0.0180 × 8,000,000 × 1.040860
= −144,000 × 1.040860
≈ −149,883.80

Since S_T = K_PUT at the baseline, MAX(S_T, K_PUT) = K_PUT:

USD_PUT = K_PUT × FC_AMT + FV_PREM_PUT
= 1.15616 × 8,000,000 + (−149,883.80)
= 9,249,280.00 − 149,883.80
= 9,099,396.20

### Retrospective — Spec Review
What the LLM got wrong or had to guess. What the spec didn't pin down: (1) it never says what "compute all hedge outcomes" should include
when the scenario is a receivable but the spec also documents a call/payable mirror — the LLM guessed the receivable-only scope was intended,
and only added the call side when explicitly asked to compare against the workbook. (2) The spec's ARGMAX-based winner labels (§5, Step 5)
don't define a tie-break rule, so when Forward and Money Market differ by $15.75 — a rounding artifact of F0_in being stored to 5 decimals while USD_MM isn't — 
the LLM and the workbook's INDEX/MATCH resolved the "winner" label two different ways (one called it a tie, the other mechanically picked MM). Neither reading is wrong,
but a spec that doesn't anticipate near-ties at a CIP-consistent forward rate is asking for exactly this kind of silent disagreement.
What that reveals about the spec. It's precise about calculation flow and loose about presentation edge cases — 
the exact place where two independent implementations (an LLM prompt and a hand-built workbook) are most likely to diverge without either being "wrong." 
§6.2's known-risks register was good at catching structural risks (implicit intersection, named-range discipline) but didn't anticipate this class of numerical-tie ambiguity.
What v2 of the spec would say differently. Two additions: (a) explicitly state whether "hedge outcomes" scope defaults to the exposure type declared in §1 (receivable)
unless the payable mirror is separately requested, and (b) define a tolerance-based tie-break for the winner/best-active-hedge labels — e.g.,
"treat strategies within the 0.05% parity tolerance as tied and label them jointly" — so the same rounding-consistency logic used for the Parity Check
(§6.3) also governs the decision labels that a CFO will actually read.
