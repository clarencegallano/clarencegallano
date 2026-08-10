# Stage 4 review — pharma exporter market data & population · Treasury sign-off

Clarence — you did something no one else in the cohort did: you **pulled a live one-year forward and then rejected it.** FXEmpire gave you mid 1.17296 with a bid/ask of 1.17190 / 1.17401, and you used the CIP-implied 1.16921 instead. Having a quote in hand and making a reasoned decision not to use it is a genuinely senior move — most people take whatever number they can find precisely *because* they found it.

Your `R_FC` justification is the sharpest single line of market reasoning I have read this stage: *"12-month Euribor — not a German Bund yield — is the rate that actually prices EUR/USD FX forwards in practice, since FX-forward dealers fund off interbank curves, not sovereign curves."* That is not a textbook answer. That is how the market actually works, and it explains why the sovereign curve is the wrong input even though it is the more obvious one.

| Criterion | Score |
|---|---|
| Data quality & provenance | 50 / 50 |
| Model resolves cleanly | 33 / 33 |
| Lab cross-check | 17 / 17 |
| **Total** | **100 / 100** |

**What you did well — and why it matters**

- **You cross-checked spot across two feeds and explained the difference.** FXEmpire 1.15616 against Yahoo `EURUSD=X` 1.1525, with the 34-pip gap correctly diagnosed as "normal cross-feed/timing spread — both feeds report the pair inside its 2026-08-07 day range, not a data error." Knowing when a discrepancy is noise and when it is a problem is the actual skill.
- **You documented the H.15 publication lag.** Observation date 2026-08-05, retrieved 2026-08-07, with the "~1-business-day lag" stated. Two timestamps, both recorded.
- **You justified DGS1 on auditability, not just convention.** "Transparently published daily with a citable, re-pullable series ID." That is the right reason to prefer a public series over a bank quote in a model someone else will inherit.
- **You carried `BASIS` and `STEP_FRAC` as named modelling conventions.** Most students leave the day-count basis and the sensitivity step buried in formulas. Naming them makes both auditable and changeable in one place, and you flagged the single-day-count simplification with a pointer to the rigorous-variant discussion.

**The real problem — this memo is missing most of itself**

The file is a provenance table and nothing else. It references sections that do not exist:

- `F0_in` says *"A live 1-year forward was pulled first... but rejected — **see §3**."* There is no §3. The most interesting decision in your entire submission — why you rejected a real quote in favour of a computed one — is a forward reference to a section you never wrote.
- `BASIS` says *"see workbook Notes-Assumptions for the rigorous-variant discussion."* That may exist in the workbook, but the memo has no day-count section of its own.
- There is no population-and-checks section, no post-population outputs, and **no FX Hedging Lab cross-check section** — which is a required deliverable for this stage.

The grade stands at 100 under this term's generous policy and because your Stage 3 audit already demonstrated you can document a check properly. But understand what happened: on the evidence in this file, a reader cannot tell whether you ran the lab, what your live forward and money-market proceeds were, or why the FXEmpire quote was rejected. The reasoning is presumably in your head and your workbook; it is not in the memo, and the memo is the deliverable.

Please add three short sections before Stage 5: **§3** (why you rejected the 1.17296 quote — I suspect the answer is that it embeds a dealer spread and cross-currency basis your model does not attempt to capture, and that the 0.00375 gap between it and your CIP forward *is* that basis, which is a genuinely interesting number worth reporting); **population & checks** (your live `USD_FWD`, `USD_MM`, parity residual, and error scan); and **lab cross-check** (actual figures from both sides, not an assertion that they agree).

**Two housekeeping items**

Your repo still carries template stubs that should be deleted: `docs/decisions/2026-08-01-lastname-hedge-framing.md` and `docs/specs/YYYY-MM-DD-lastname-scenario-spec.md` (both 1 byte). Also `docs/spreadsheets/README.mb` is a typo for `.md`. And your build audit is dated **2026-08-26** — three weeks in the future.

**Next — Stage 5**

Hand the workbook and spec to an LLM, get its analysis, then break it. Recompute at least three outputs by hand with explicit arithmetic. Your §3 — the rejected live forward — is the strongest material you have for the spec retrospective, so write it down properly.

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
