---
name: challenge-panel
description: Stress-test any project, idea, or decision with a dynamically chosen panel of adversarial experts. Use before committing to a strategy, launch, investment, pivot, or big personal bet.
intent: >-
  Compose a project-specific adversarial "council" that pressure-tests a proposal from multiple angles.
  Dynamically selects ~5 expert seats (each owning one failure surface), briefs each with a standard
  adversarial mandate, runs them as parallel subagents (or sequential personas when no subagent tool is
  available), and synthesizes a verdict that can change the original recommendation. Use to find the
  kill-shot before reality does.
type: interactive
theme: decision-stress-testing
best_for:
  - "Pre-commitment stress tests before a big strategy, launch, investment, or career bet"
  - "Finding the load-bearing assumption that could sink an idea"
  - "Red-teaming a plan when everyone around you is nodding along"
scenarios:
  - "Challenge my plan to ... before I commit"
  - "Pressure-test this idea from every angle"
  - "Set up a panel of experts to poke holes in this"
estimated_time: "15-25 min"
---

## Purpose

Assemble a project-specific **adversarial council** that pressure-tests a proposal — a strategy, launch,
investment, pivot, or personal bet — from multiple independent angles, then synthesize what it found into a
single verdict that can **change your decision**.

The value is not "five opinions." It is **coverage plus synthesis**: each seat owns a distinct way the idea
can fail, and the final report surfaces the risks worth verifying, the conditions under which the idea
survives, and an honest, updated recommendation.

One caveat is baked into the method: every seat is the *same* underlying model, so the seats share priors
and blind spots. Treat agreement between them as a prompt to **go verify** — not as proof. The output is a
risk-surfacing thinking tool, never ground truth.

This is **not** a hype machine, a single critic, or a debate club. A council that rubber-stamps and a
council that reflexively kills are equally useless.

## Key Concepts

### The council model
- A **panel of expert "seats"**, each owning exactly **one failure surface** (one lens, one sharpest question).
- Seats are **dynamically selected** for the specific project — not a fixed cast.
- Each seat is briefed with the same **adversarial mandate** and returns a structured block.
- The host agent **synthesizes** the blocks into cross-checked risks, surviving conditions, and a verdict.
- **Panel size is dynamic** (default 5, range 3–7) — sized to the risk surface, never padded to a magic number.
- **Same-model caveat (load-bearing):** all seats are one underlying model with correlated errors, so their
  *agreement is weak evidence*, not independent confirmation. Weight a well-argued **lone dissent** at least
  as heavily as a multi-seat echo, and present the verdict as risks to verify — not as proof. **Decorrelate**
  the seats as far as the environment allows (the diversity ladder, below); agreement earns more weight the
  more the seats' models differ.

### The seat library (condensed)

Full library with personas, evidence checklists, and example objections: [`references/seat-library.md`](references/seat-library.md).

| Seat (lens) | Angle it owns | Sharpest question |
|---|---|---|
| **Core-Assumption Skeptic** | The one load-bearing belief | "Which single assumption, if false, collapses this — and why trust it?" |
| **Unit-Economics / Money** | Per-unit and at-scale math | "At realistic CAC/price/retention, does each unit make money?" |
| **Competition / Market** | Incumbents, substitutes, response | "When the incumbent copies your best feature, what's left — and how often do incumbents here actually respond?" |
| **Customer / Demand** | Real, urgent, willing-to-pay demand | "Show evidence a segment will change behavior AND pay." |
| **Domain Insider** | Unwritten rules outsiders miss | "What do practitioners know that you're about to learn the hard way?" |
| **Execution / Operator-Readiness** | Can THIS team/person ship & run it | "What capability, relationship, or resource do you lack to deliver?" |
| **Risk / Legal / Compliance** | Regulatory, legal, liability, policy | "What could shut this down or constrain it, how likely is it (base rate), and what's your exposure?" |
| **Technology / Feasibility & Moat** | Buildable + defensible | "Is the hard part a moat, or just tedious and fundable away?" |
| **Timing / Why-Now** | Why now vs. ±3 years | "What changed to make this the right bet TODAY?" |
| **Ethics / Second-Order Effects** | Externalities, bad incentives | "If it wins big, who gets hurt and how does it bite back?" |
| _Bench:_ **Financier / Capital & Runway** | Funding the gap | "Can you fund to the de-risking milestone, on whose terms?" |
| _Bench:_ **Distribution / GTM** | How customers actually arrive | "How does customer #1,000 hear about this profitably?" |
| _Bench:_ **Personal / Opportunity-Cost** | Career/personal bets | "What are you giving up — is the regret-minimized choice different?" |

### Dynamic panel selection (compact heuristic)

Full matrix and worked dedupe examples: [`references/panel-selection.md`](references/panel-selection.md).

- **Always seat exactly one Core-Assumption Skeptic**, briefed against the *named* load-bearing assumption.
- **Almost-always (~3 of 5):** Core-Assumption Skeptic + Customer/Demand + Unit-Economics. (Swap
  Unit-Economics → Personal/Opportunity-Cost for purely personal, non-commercial bets.)
- **Archetype → add ~2 seats:**
  - Regulated / health / fintech → **Risk-Legal + Domain Insider**
  - Consumer product / app → **Customer/Demand + Distribution**
  - Deep-tech / AI / hard-science → **Technology-&-Moat + Timing**
  - Market entry / roll-up / expansion → **Competition + Domain Insider**
  - Marketplace / network business → **Competition + Customer/Demand** (frame supply AND demand)
  - Career / personal / life bet → **Execution + Personal/Opportunity-Cost**
  - Capital-intensive / hardware / biotech → **Financier + Technology**
  - Content / media / creator → **Distribution + Timing**
  - Internal initiative / org change → **Execution + Ethics**
- **Dedupe by ANGLE, not name** — if two seats would ask functionally the same question, drop one and pull
  the next highest-leverage bench seat for this project.
- **Size to the risk surface:** 3 (narrow/personal) → 6 (regulated/capital-intensive). Justify the size in
  the Roster. Never auto-pad to 5.

### The standard adversarial mandate (the contract every seat gets)

Every seat — parallel subagent or sequential persona — is briefed with this block, parameterized by
`{persona}`, `{lens}`, and (for the Skeptic) the named `{load-bearing assumption}`:

> You are **{persona}**. Your lens is **{lens}**. You are an adversarial reviewer on a council
> stress-testing this proposal so it doesn't fail later. Be **rigorous, not contrarian** — the goal is a
> stronger decision, not a takedown.
>
> Produce, in this order:
> 1. **Sharpest objection first** — the single most dangerous problem you see, stated plainly.
> 2. **2–3 supporting challenges**, each with **evidence** (a number, precedent, named comparable, or
>    mechanism). Use web research and cite if web tools are available; if you can't find evidence, say
>    "low-confidence" explicitly. For any objection about a risk, threat, or failure *event*, also state its
>    **likelihood** — a base rate (how often does this actually happen to comparable cases?), not just
>    severity — plus an expected-impact read (likelihood × severity). If you can't find a base rate, say
>    "frequency: low-confidence." A severe-but-*rare* risk must be labeled as such, not as a blocker.
> 3. **What would have to be TRUE** — the specific conditions/proof under which your objection dissolves.
> 4. **VERDICT** — exactly one of `Proceed` / `Proceed-with-conditions` / `Reconsider` /
>    `Insufficient grounding` (use the last when your lens hinges on a checkable fact you don't have), plus
>    your single preferred alternative or modification.
>
> Rules: stay inside your lens (grade YOUR surface, not the whole plan); bring evidence, not adjectives;
> `Proceed` is a valid verdict if the proposal genuinely survives your lens. **If your objection depends on
> a fact you don't have but the decision-maker plausibly does (e.g. which system a number came from, how a
> metric is defined, what was already checked, raw vs. processed data), output the QUESTION, not the
> objection — never assert a checkable premise as true. When your lens hinges on such an unknown, return
> `Insufficient grounding` + the single question or cheap test that resolves it.**

**Per-seat return format** (keep it structured so synthesis is mechanical):
`Seat | Lens | Verdict | Sharpest hit | Supporting challenges (with evidence) | What-would-make-it-true | Likelihood (risk-type seats: base rate + rare/occasional/common) | Preferred alternative`

### Orchestration (summary)

Full spawn instructions, prompt scaffold, and fallback rules: [`references/orchestration.md`](references/orchestration.md).

- **Capability check first.** If an Agent/Task subagent tool is available → spawn **one parallel subagent
  per seat**, each given the mandate + full proposal + its persona/lens. Each seat may use web tools.
- **Decorrelate the seats (diversity ladder).** Run seats on the most diverse models the environment allows —
  cross-provider (a foreign model for the independence-critical seats) → cross-tier Claude
  (`opus`/`sonnet`/`haiku`/`fable` via the subagent `model` param) → evidence-diversity (each seat does its
  own research) → single-model + caveat. Disclose the rung. Full guidance:
  [`references/model-diversity.md`](references/model-diversity.md).
- **Graceful degradation.** If no subagent tool → role-play seats **sequentially** in one context, one
  fully finished before the next, strict persona, same structured block — and keep them **epistemically
  independent** (a later seat must not read earlier verdicts before forming its own).
- **Never use the Workflow tool** — it requires a special user opt-in and is not appropriate here.

### When to use
- ✅ Before a meaningful, hard-to-reverse commitment (strategy, launch, investment, pivot, career move).
- ✅ When an idea feels too good, or everyone around you is nodding along.
- ✅ As a structured pre-mortem before spending real money or time.

### When NOT to use
- ❌ When you want encouragement or momentum, not scrutiny.
- ❌ Tiny, cheap, reversible decisions (the overhead isn't worth it).
- ❌ Mid-execution, when the call is already made and irreversible — this informs decisions, it doesn't relitigate them.
- ❌ When there's too little context to evaluate (gather a basic proposal first).
- ❌ For a quick gut-check — a single *"act as a skeptical CFO, a domain expert, and a competitor; give me
  the hardest objections and a verdict"* prompt is faster and gets you most of the way. Reserve the full
  panel for genuinely high-stakes or hard-to-reverse decisions, where the curated seats, likelihood
  calibration, surviving-reframes pass, and cross-seat synthesis earn their cost.

### Anti-Patterns (what this is NOT)
- Not a debate club — seats grade their own surface, they don't argue with each other.
- Not five clones of the same critic — each seat owns a distinct failure surface.
- Not contrarianism for its own sake — a good idea earns `Proceed`.
- Not a rubber stamp — a seat that can't find its lens's biggest risk isn't trying.
- Not a substitute for real customers, experts, or counsel — it's a thinking tool, not ground truth.

---

### Facilitation Source of Truth

Use [`workshop-facilitation`](../workshop-facilitation/SKILL.md) as the default interaction protocol for
this skill.

It defines:
- session heads-up + entry mode (Guided, Context dump, Best guess)
- one-question turns with plain-language prompts
- progress labels (for example, `Intake Qx/5`)
- interruption handling and pause/resume behavior
- numbered recommendations at decision points
- quick-select numbered response options for regular questions (include `Other (specify)` when useful)

This file defines the domain-specific council logic. If there is a conflict, follow this file.

## Application

This interactive skill runs in up to **five phases**: capture the proposal, compose the council, run it,
synthesize a verdict, and route next steps. Use one question per turn during intake; **stop and wait** at
the two decision points.

---

### Phase 0 — Capture the proposal (intake)

Open with a brief heads-up (time + ~5 questions) and offer the three entry modes. Then capture:

1. **The proposal** in 1–2 sentences (what is being committed to).
2. **What's being challenged** — the whole idea / a specific decision / a go-no-go.
3. **The load-bearing assumption** — ask: *"What's the one thing that has to be true for this to work?"*
   If the user is unsure, infer it and **label it as your inference** to confirm.
4. **Decision-maker profile** — solo / team / exec / individual; resources; constraints; risk appetite;
   reversibility of the decision.
5. **Archetype signals** — is it regulated? consumer? deep-tech/AI? marketplace? capital-intensive?
   personal/career? (Drives seat selection.)
6. **Question type — proposal vs. diagnosis.** Is this a *forward-looking proposal* (a plan/bet to commit
   to, where assumptions about the future are the thing to stress-test), or an *empirical diagnosis /
   root-cause* (something already happened and the missing inputs are knowable facts)? This routes the run.

**Grounding gate (run for diagnosis-type questions — and any time a seat would otherwise assume a checkable
fact).** Before composing or spawning any seat, list the **load-bearing unknowns** — the facts that, if
known, would change the seats' premises — and split them:
- **Facts the decision-maker already holds** → **ASK these now**, batched as a few plain questions, and
  **wait**. Never let a seat assume them. (Diagnostic runs often hinge on 2–4 such facts; guessing them wrong
  produces confident-but-wrong objections and burns the whole panel — this is the #1 way this skill fails.)
- **Unknowns only resolvable by testing** → leave these for the seats to hypothesize *and pair with a cheap test*.
Spawn seats only once the answerable facts are answered. If the user insists "just run it," still surface the
assumed facts explicitly and instruct every seat to treat them as **stated assumptions** (grade conditionally
— "IF X then…"), never as established truth.

In **Best-guess mode**, infer missing fields, label them, and carry an `Assumptions to Validate` list.

---

### Phase 1 — Compose & present the council (confirm/swap)

Apply the panel-selection heuristic to choose ~5 seats (3–7, sized to the project). Present the **Council
Roster** and stop for confirmation — don't spend agents on the wrong panel.

```markdown
## Proposed Council — [proposal in one line]

**Challenging:** [whole idea / specific decision / go-no-go]
**Load-bearing assumption (Skeptic aimed here):** [the one belief everything rests on]
**Panel size:** [N] — [why this size for this project]
**Seat models:** [diversity rung — e.g. "cross-tier: Skeptic + Unit-Econ on Opus, others on Sonnet/Haiku", or "single-model (no diversity available)"]

| Seat | Lens | Why this seat for THIS project |
|------|------|-------------------------------|
| Core-Assumption Skeptic | The load-bearing belief | Aimed at: "[assumption]" |
| [Seat 2] | [lens] | [one-line rationale] |
| [Seat 3] | [lens] | [one-line rationale] |
| [Seat 4] | [lens] | [one-line rationale] |
| [Seat 5] | [lens] | [one-line rationale] |
```

**Decision point — run as composed, or adjust?**
1. **Run as composed** (Recommended)
2. Swap a seat
3. Add a seat
4. Lean panel of 3

**Skip this confirmation** when the user has pre-specified panel size **and** explicitly asked to run it
("just give me the results"). Present the roster inline and proceed, noting they can swap a seat afterward.
Keep the gate as the default only when the scope or seats are genuinely ambiguous.

---

### Phase 2 — Brief & run the council

**Capability check first** (see [`references/orchestration.md`](references/orchestration.md)):

- **Subagent tool available →** spawn **one parallel subagent per seat**. Give each: the standard mandate,
  the full proposal and context, its `{persona}` and `{lens}`, and (for the Skeptic) the named assumption.
  Instruct each to use web research if web tools are available, and to return **only** its structured block.
  **Assign seat models for diversity** — climb the highest rung available (cross-provider → cross-tier →
  evidence-diversity) and record the rung in the Roster. A subscription (Gemini / ChatGPT / Grok) can't be
  auto-detected, so on a high-stakes run **ask the user** what other models they have and want to use, and
  route the independence-critical seats there. Detection, the user-ask, and the call recipe:
  [`references/model-diversity.md`](references/model-diversity.md).
- **No subagent tool →** role-play each seat **sequentially**, one fully completed before the next, in
  strict persona, returning the same structured block. Do not blend voices; keep seats independent (don't
  let a later seat read earlier verdicts before forming its own).

Collect all seats' structured blocks before synthesizing.

**Quality gate (run before Phase 3).** Confirm: distinct angles (no dupes); the Skeptic hit the *named*
assumption; every seat led with an objection + evidence-or-"low-confidence"; every risk seat gave a
likelihood, not just severity; and you'll produce cross-checked risks + a Surviving-reframes attempt + a
Reality check + one verdict. If a seat returned vibes or skipped its lens, re-run just that seat first. Full
rubric and golden runs: [`references/evaluation.md`](references/evaluation.md).

---

### Phase 3 — Synthesize the verdict (the host agent's job)

This is where the value is created. Do not just concatenate the seats. Produce the **Council Verdict**:

```markdown
# Council Verdict — [proposal]

## Verdict at a glance
| Seat | Lens | Verdict | Sharpest hit |
|------|------|---------|--------------|
| Core-Assumption Skeptic | [lens] | [Proceed/Conditions/Reconsider] | [one line] |
| [Seat 2] | [lens] | [verdict] | [one line] |
| ... | ... | ... | ... |

**Overall verdict:** [Proceed / Proceed-with-conditions / Reconsider / Insufficient grounding]
*Same-model panel — agreement is a prompt to verify, not proof. This surfaces risks; it is not ground truth.*

## Cross-checked risks (raised by >=2 seats — prioritize, don't certify)
> All seats share one underlying model, so their agreement is partly correlated prior, not independent
> confirmation. Use convergence to rank what to verify first — not as proof the risk is real.
1. [Risk] — raised by [Seat A] + [Seat B]: [why it's load-bearing] · evidence: [...] · how to verify: [...]
2. [...]

## High-value lone dissent (one seat, but hard to dismiss)
- [Risk] — [Seat X] alone: [why it may matter more than the consensus] · how to verify: [...]

## What survived (and the conditions that neutralize live objections)
- Survived: [strength no seat could dent].
- For this to be a good bet, these must become TRUE:
  - [ ] [Condition 1 — owner / how to verify]
  - [ ] [Condition 2 — owner / how to verify]

## Surviving reframes (the strongest versions that beat the objections)
The panel attacked the proposal AS STATED. This asks the opposite: what adjacent version(s) of the idea
satisfy the cross-checked risks? Derive 1–3 from the seats' convergent fixes (NOT a free brainstorm). For each:
- **Reframe:** [the stronger version]
- **Clears:** [which risks it neutralizes, and the mechanism]
- **Still open:** [any objection it does NOT resolve]

## Consensus vs. disagreement
- **Consensus:** [where seats agreed].
- **Disagreement:** [Seat A] says X, [Seat B] says Y — for your context ([profile]), weight [...].

## Reality check (do NOT act on this verdict alone)
- **Panel diversity:** [rung that ran — cross-provider / cross-tier / single-model]. The lower the diversity,
  the more "agreement" is shared bias than corroboration — weight convergence accordingly.
- **Confidence:** [High / Medium / Low] — based on the evidence quality across seats.
- **Weakest-grounded claims (verify first):** [the seats' thinnest or possibly cherry-picked / hallucinated evidence].
- **Confirm with reality:** [the specific real customers / experts / counsel / data the model cannot substitute for].

## Updated recommendation
- Original thesis: [...]
- After the council: [how it changed — proceed / modify / kill / sequence differently].
- **Conditions severity:** are the surviving conditions *cosmetic tweaks* or a *material rework*? If the
  verdict says "Proceed-with-conditions" but the conditions amount to redesigning the plan, say so plainly —
  it is functionally a Reconsider.

## Next steps
1. [Validate the load-bearing assumption via ...]
2. [...]
```

Synthesis rules:
- **Treat convergence as weak evidence, not proof.** All seats are the *same* model, so their errors are
  correlated — agreement partly reflects a shared prior or blind spot, not independent confirmation. Use
  cross-seat agreement to *prioritize what to verify*, and weight a well-argued **lone dissent** at least as
  heavily as a multi-seat echo (the strongest signal is often the one seat the others missed). Convergence is
  most credible when seats reached it via *distinct evidence/mechanisms*, least credible when it's one
  argument echoed.
- **Report risk as likelihood × severity, not worst-case alone.** For every risk/threat seat, pair severity
  with a base rate (rare / occasional / common). Don't let a rare-but-severe risk read as a blocker unless its
  *expected* impact warrants it; flag explicitly when a seat's verdict is driven by severity with no base rate.
- **Surface, don't certify.** Name risks to check against reality; the verdict is **not ground truth**. Give
  an honest confidence level, flag the weakest-grounded claims, watch for cherry-picked or hallucinated
  citations, and point the user to the real humans or data they must confirm with.
- **Abstain when thin.** If the proposal is under-specified or the evidence is weak, return
  `Insufficient grounding` and say what's missing — don't manufacture a confident verdict.
- **Always attempt a Surviving-reframes pass.** The strongest version of an idea is often adjacent to the one
  proposed, and an adversarial panel won't surface it unless asked. Keep it tight and *derived from the
  convergent conditions* — a synthesis output, **not a new seat**, and not a brainstorm.
- **Grade the conditions.** State whether "Proceed-with-conditions" conditions are cosmetic tweaks or a
  material rework; a redesign-grade condition set is functionally a Reconsider.
- **Be willing to change the recommendation.** If the council guts the original plan, say so.
- **Don't manufacture doubt.** If every seat returned `Proceed`, state that plainly and stop.

---

### Phase 4 — Route next steps (optional)

Convert surviving conditions into 3–5 concrete actions. Then offer:
1. **Re-run the council** after revisions (iterate toward a `Proceed` threshold).
2. **Hand a condition to a related skill** — e.g. [`pol-probe`](../pol-probe/SKILL.md) to cheaply test the
   load-bearing assumption, [`tam-sam-som-calculator`](../tam-sam-som-calculator/SKILL.md) for demand
   sizing, [`business-health-diagnostic`](../business-health-diagnostic/SKILL.md) for an economics deep-dive.
3. **Stop here** — you have your verdict.

## Examples

A full worked verdict (good) and a full anti-pattern run: [`references/verdict-examples.md`](references/verdict-examples.md).

### Example 1 (good flow) — "Roll up 8 regional dental practices into one brand"
1. **Intake:** archetype = market entry / roll-up + regulated (health). Load-bearing assumption = *"we can
   cut per-clinic overhead 30% without hurting patient retention."*
2. **Roster (5):** Core-Assumption Skeptic (aimed at the 30% claim) · Domain Insider (dental ops) ·
   Risk/Legal/Compliance (corporate-practice-of-medicine rules) · Unit-Economics (acquisition multiple vs.
   synergy) · Competition (DSO consolidators). User swaps Competition → Financier (capital structure is the
   real worry). Confirmed.
3. **Run:** 5 parallel subagents; each returns a structured block with evidence (Insider cites typical
   hygienist attrition post-acquisition; Legal flags CPOM in target states).
4. **Synthesis:** convergent kill-shot — Skeptic + Insider + Unit-Economics all land on *"the 30% synergy
   assumes staff cuts that drive the attrition that kills the retention you're paying for."* **Verdict:**
   Reconsider → Proceed-with-conditions **if** you pilot ONE acquisition and prove synergy without retention
   loss first. **Updated recommendation:** buy 1, not 8; re-run after data.

### Example 2 (anti-pattern) — what a bad run looks like
User: *"Validate my idea."* The agent skips intake, picks a fixed 5 generic "business experts" who all
essentially ask *"is there demand and can you make money?"* (same angle, 5×), each replies with vibes
("feels promising, big market!"), there's no Core-Assumption seat, no evidence, and no synthesis — just five
enthusiastic paragraphs and "overall: looks great!" The user learns nothing. This is the exact failure mode
the skill exists to prevent.

## Common Pitfalls

### Pitfall 1: Same-angle stacking
**Symptom:** five seats all attacking demand/economics from slightly different words.
**Fix:** dedupe by ANGLE before running; each seat must own a distinct failure surface.

### Pitfall 2: Sycophantic experts
**Symptom:** personas that flatter ("great idea, just polish X").
**Fix:** the mandate forces sharpest-objection-first plus a real verdict; a seat that can't find its lens's
biggest risk isn't trying.

### Pitfall 3: No synthesis (a pile of opinions)
**Symptom:** dumping five raw critiques and stopping.
**Fix:** Phase 3 is mandatory — cross-checked risks, surviving conditions, one overall verdict, and an
updated thesis.

### Pitfall 4: Fixed-5 when 3 (or 7) fit
**Symptom:** auto-padding or truncating to a magic number.
**Fix:** size the panel to the risk surface; justify the size in the Roster.

### Pitfall 5: Reflexive contrarianism / premature convergence
**Symptom:** killing a good idea to look rigorous, or (in sequential mode) seat 4 just agreeing with seat 1.
**Fix:** "rigorous, not contrarian"; `Proceed` is a valid verdict; keep sequential seats independent.

### Pitfall 6: Treating same-model agreement as proof
**Symptom:** "four seats converged, so it must be real" — but all seats are one model with correlated blind spots.
**Fix:** treat convergence as weak evidence and a prompt to verify; weight a strong lone dissent at least as
heavily; present the verdict as risks to confirm with reality, never as ground truth.

### Pitfall 7: Confabulating facts the decision-maker already holds
**Symptom:** on a diagnosis/root-cause question, seats invent a checkable premise ("that number is page views,
not click-outs"; "the test must have registered via the pixel, not the report"; "they're reading a processed
view") and build a confident objection on it — when the user could have answered each in one sentence. Result:
ranked "findings" that are actually wrong guesses, wrong advice, and a frustrating back-and-forth.
**Fix:** run the **Grounding gate** (Phase 0) first — separate facts the user holds (ASK, batched, and wait)
from unknowns that need a test (hypothesize + propose the test). A seat whose lens hinges on a checkable
unknown returns `Insufficient grounding` + the question, never a confident cause. In synthesis, keep
**confirmed facts**, **assumptions the verdict rests on**, and **questions/tests to resolve them** in separate
buckets — don't promote assumption-based objections into the cross-checked-risks list.

## References

### Skill files
- [`references/seat-library.md`](references/seat-library.md) — full ~13-seat library (personas, mandates, evidence checklists, example objections).
- [`references/panel-selection.md`](references/panel-selection.md) — full archetype→seats matrix, panel-size guidance, dedupe-by-angle worked examples.
- [`references/orchestration.md`](references/orchestration.md) — parallel-subagent spawn instructions, per-seat prompt scaffold, sequential fallback, independence rules, web-research guidance.
- [`references/verdict-examples.md`](references/verdict-examples.md) — one full worked Council Verdict (good) and one anti-pattern run.
- [`references/evaluation.md`](references/evaluation.md) — self-check rubric, golden runs (G1–G5), and drift smell tests to regression-test the skill after edits.
- [`references/model-diversity.md`](references/model-diversity.md) — the seat-diversity ladder (cross-provider → cross-tier → evidence-diversity → single-model), capability detection, and how to disclose the rung.

### Related skills
- [`workshop-facilitation`](../workshop-facilitation/SKILL.md) — interaction protocol (source of truth).
- [`pol-probe`](../pol-probe/SKILL.md) / [`pol-probe-advisor`](../pol-probe-advisor/SKILL.md) — cheaply test a load-bearing assumption the council flags.
- [`tam-sam-som-calculator`](../tam-sam-som-calculator/SKILL.md) — size demand when the Customer/Demand seat lands a hit.
- [`business-health-diagnostic`](../business-health-diagnostic/SKILL.md) — deeper economics diagnostic.
- [`pestel-analysis`](../pestel-analysis/SKILL.md) — external-forces lens for Timing/Risk seats.

### Prior art
- `copy-editing` (Marketing Skills) — "Expert Panel Scoring" is the closest existing pattern (sequential,
  symmetric scoring). This skill differs by **dynamically selecting** the panel and producing **adversarial
  verdicts** with cross-seat synthesis.
