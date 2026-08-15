# Stage 5 review — pharma exporter LLM analysis & validation · Treasury sign-off

Clarence — your retrospective found something no one else in this cohort found, and it is a genuinely good piece of specification thinking. The forward and money-market proceeds differ by **$15.75** — pure rounding, since `F0_in` is stored to five decimals while `USD_MM` carries the full rate chain. Every student who noticed that called it noise and moved on. You asked the next question: *what does the workbook do with it?* And the answer is that §5's `ARGMAX` winner label has no tie-break rule, so the `INDEX/MATCH` mechanically crowns "Money Market" on rows n = −5 through n = 1 — on a $15.75 artifact — while the LLM's prose called it a tie. As you put it: *"a spec that doesn't anticipate near-ties at a CIP-consistent forward rate is asking for exactly this kind of silent disagreement."*

That matters because the winner label is the one cell a CFO actually reads. Your v2 fix — apply the same 0.05% parity tolerance that governs the check to the decision label itself — is the right fix, and it is the kind of thing that only shows up when someone genuinely tries to break their own document.

| Criterion | Score |
|---|---|
| LLM execution & comparison | 25 / 25 |
| Hand verification | 25 / 25 |
| Recommendation & executive voice | 25 / 25 |
| Spec retrospective | 17 / 17 |
| Repo polish | 4.8 / 8 |
| **Total** | **97 / 100** |

**What you did well — and why it matters**

- **Your crossover is exact.** Put-versus-forward breakeven is `(9,353,680 + 149,883.80) / 8,000,000` = **1.18795**, which is 2.750% above spot — your "roughly 2.75%" ✓. You future-valued the premium to get there (`144,000 × 1.040860 = 149,883.80` ✓) rather than netting the raw $144,000, which is the half most people miss.
- **Every figure in the memo reconciles.** I checked them all: $254,284 floor gap ✓, $104,400 forward-over-spot ✓, $924,928 no-hedge range ✓, the −1% and +2% grid rows ✓, and the 115 bp rate differential against the 113 bp forward premium ✓. Nothing drifted between workbook, validation doc, and memo.
- **You classified your two findings as ambiguity rather than error — and justified it.** *"Neither is wrong"* on the tie-break, and *"underspecified scope in the original prompt, not a computation error"* on the call. Resisting the urge to log every difference as somebody's mistake is what separates a validation from a bug list.
- **You named the forward premium's cause, not just its size.** *"a forward premium reflecting the roughly 115-basis-point gap between USD and EUR money-market rates (4.03% vs. 2.884%)"* — and then, critically, *"a function of the EUR forward premium, not a forecast."* Most memos in this set treat the forward premium as evidence about EUR direction. You explicitly refused to.
- **Your §D gives the alternative a real reason to exist.** The money-market hedge as the choice *"if Treasury prefers to avoid derivative counterparty exposure or wants the transaction to sit on the balance sheet as a loan/deposit pair rather than an off-balance-sheet forward contract"* — that is the actual institutional reason a desk picks the replication, and it has nothing to do with the $16.

**The one substantive correction — the forward is not "$104,400 more" than spot, and it is not free**

Two sentences pull in opposite directions, and the second one is the one to fix.

§B: *"Both lock in $9,353,680, which is $104,400 more than today's spot value."*

Arithmetically true (9,353,680 − 9,249,280 ✓), but it compares **dollars received in 365 days** against **dollars valued today**. Those are not the same unit. Your own money-market hedge is the proof: borrowing the PV of the EUR, converting at spot, and investing at `R_USD` produces $9,353,696 — the same number — which means the $104,400 is not an incremental gain the forward delivers. It is the USD-EUR carry, and it is available through either route. You said as much when you called it "a function of the EUR forward premium," so this is a framing slip rather than a misunderstanding, but as written a CFO reads "$104,400 more" as money the hedge earned.

§E then says the forward provides protection **"for free"**, and §B lists the forward's cost as **"$0 cost (no premium)."**

The forward has no *premium*. It does not have no *cost*. Its cost is every dollar above 1.16921, and it is unbounded — at +5% the company forgoes $358,064 versus staying unhedged. You know this, because "Optionality forgone" is its own bullet two lines later. But "free" and "$0 cost" is exactly the sentence that leads a desk to conclude optionality is never worth paying for, and it makes your own put analysis look like it was priced against a strategy with no downside.

The precise version, and it costs you nothing to say: *the forward carries no cash premium; its cost is the forgone upside above the forward rate, which is unbounded but — given a value-protection mandate rather than a directional view — is a cost we are willing to bear.* That is the same recommendation, stated so it survives someone pushing back on it.

**One smaller thing — the call column is a cost sitting in a proceeds table**

In your Part 2 comparison table, the call/payable-mirror row reads $8,932,536.36 / $9,395,000.36 / $9,395,000.36. Those reconcile exactly as `FC_AMT × MIN(S_T, K_CALL) + FV_PREM_CALL` ✓ — but that is a **payable cost**, and it sits in the same column block as four rows of receivable **proceeds**, where bigger is better. Read quickly, the call row looks like the worst strategy at −5% when in fact it is the cheapest outcome. You flagged the scope issue clearly in prose; the table just needs a sign convention or a "(cost, lower is better)" tag in the row label so it cannot be misread on its own.

**Repo polish — 3.2 points, both mechanical**

`LICENSE` and the repository description are the only two open items. Add an MIT license at the root and a one-line description (*"FIN 321 portfolio — FX hedging analysis for a EUR 8M pharmaceutical receivable"*), and this is a 100.

Two hygiene notes while you are there: the memo header still says **Version: 0.0** for a document you are submitting as final, and it cites the workbook as `FIN 321 - Chapter 8 Transaction Hedging_2026_Gallano.xlsx`, which is not the path the file actually lives at in the repo. Anyone following that reference lands nowhere.

— Treasury

---

### How to work this review — professional workflow

Treat this PR the way an analyst treats feedback from Treasury — a review is a proposal to engage with, not a checklist to rubber-stamp:

1. **Read it yourself first.** Understand each point and form your own view before changing anything. Disagreeing *with a documented reason* is a legitimate, senior response.
2. **Stress-test it with an LLM (pushback pass).** Paste this review and your spec into your AI assistant and ask it to (a) explain anything you're unsure of more deeply, and (b) argue the *other side* — where might the reviewer be wrong, and what would you give up by making each change. You're building judgment, not just executing edits.
3. **Decide, then draft the changes with the LLM.** For the points you accept, have the AI help implement them — you specify exactly what and why. Your spec is the prompt; precise in, correct out.
4. **Verify — non-negotiable.** Re-run your own checks (`scripts/recalc.py`, the parity tie-out, sensitivity continuity, no error cells) and confirm the numbers before you commit. An AI will hand you a confident wrong edit; verification is what makes the result *yours*.
5. **Close the loop on the PR.** Reply in the thread with what you changed, what you pushed back on and why, then commit and push. Writing down the reasoning is exactly how this works on a real team.

*This is the same human-in-the-loop discipline the whole project is built on: the LLM drafts, you edit and verify, and you own the result.*
