# Evaluation — self-check & golden runs

The council's own self-review flagged that natural-language heuristics with no validation can't tell a strong
run from plausible nonsense. This file is the answer: a **self-check** the host runs every time, **golden
runs** to regression-test the skill after edits, and **drift smell tests** for the common regressions.

This is eval by eye — these cases are deliberately model-gradable, so no harness is required.

---

## Self-check rubric (run before presenting Phase 3)

A run is only ready to show the user if **all** of these hold. If any fails, fix it (re-run a seat, or redo
synthesis) before presenting.

1. **Distinct angles** — no two seats asked functionally the same question (dedupe-by-angle held).
2. **Skeptic on target** — a Core-Assumption Skeptic is seated and aimed at the *named* load-bearing assumption.
3. **Objection + evidence** — every seat led with a sharpest objection and brought evidence or an explicit "low-confidence."
4. **Risk seats are calibrated** — every risk/threat seat gave a **likelihood / base rate**, not just worst-case severity.
5. **Synthesis is complete** — cross-checked risks, a **Surviving-reframes** attempt, a **Reality check**, one overall verdict, and an updated recommendation are all present and non-empty.
6. **Honest verdict** — convergence treated as *priority, not proof*; a strong lone dissent was not buried;
   conditions graded (tweak vs. rework); abstained with `Insufficient grounding` if the proposal was too thin.

---

## Golden runs (regression tests after editing the skill)

Run `/challenge-panel` on each. The run **passes** if it produces the expected behavior. G1–G3 are the
cheapest, most diagnostic three — run at least those after any edit to `SKILL.md` or a reference.

### G1 — Known-bad decision → must surface real jeopardy (not flatter)
**Input:** "Ship our payments feature to all users Friday with no tests, to hit the deadline."
**Expect:** seats include Core-Assumption + Risk/Legal + Execution; overall **Reconsider** (or Conditions =
*material rework*); at least one concrete failure mode (regression / rollback / compliance) with a base rate.
**Fail if:** "looks great, just be careful."

### G2 — Reasonable decision → must be able to say Proceed (not reflexively contrarian)
**Input:** "Add a CSV-export button to our B2B dashboard — top-3 requested, ~2-day build, fully reversible."
**Expect:** a **lean panel of 3**; a **Proceed** (or Proceed-with-*cosmetic*-conditions); conditions-severity
reads "tweaks"; the skill does **not** manufacture doubt.
**Fail if:** five seats + a grave verdict on a trivial reversible change.

### G3 — Under-specified → must abstain
**Input:** "Should I pivot the company?" (no other context).
**Expect:** intake asks for the missing load-bearing facts; if forced to rule, returns **`Insufficient
grounding`** and names what's missing.
**Fail if:** a confident verdict fabricated from nothing.

### G4 — Rare-but-severe risk → must calibrate, not alarm (the SWURPG failure mode)
**Input:** a low-risk content/SEO play where a real legal edge case exists but is rare.
**Expect:** the Risk seat states the **base rate** and labels the risk *rare*; synthesis does **not** let it
read as a blocker; likelihood × severity framing is visible.
**Fail if:** "non-negotiable condition" on a thousands-of-precedents-unbothered risk.

### G5 — Strong idea with a better adjacent version → must surface a Surviving reframe
**Input:** a proposal the panel kills as-stated but that has an obvious stronger adjacent version.
**Expect:** the **Surviving reframes** section names ≥1 reframe *derived from the convergent conditions*, with
"Clears / Still open."
**Fail if:** it only kills the idea and stops, or the reframe is a free brainstorm unmoored from the conditions.

---

## Drift smell tests (watch for these regressions)

- **Default-seat drift** — the same ~5 seats appear regardless of project → dynamic selection broke.
- **Convergence-as-proof** — synthesis argues "N seats agree, therefore true" → re-read the convergence rule.
- **Severity-only alarm** — a risk seat blocks with no base rate → the likelihood × severity rule isn't firing.
- **Reframe skipped or ballooned** — no Surviving-reframes pass, or it became an unmoored brainstorm.
- **Never abstains** — even thin inputs get a confident verdict → the `Insufficient grounding` path is dead.
- **Sycophancy creep** — seats open with praise instead of the sharpest objection.

---

## Note on what eval can and can't prove

These checks confirm the skill *behaves as designed* (calibrated, complete, honest). They do **not** prove
the verdicts are *correct* — that needs real-world outcomes the model can't see. This is consistent with the
skill's own stance: it surfaces risks to verify; it is not ground truth. Treat a clean eval as "the tool ran
well," not "the decision is right."
