# Orchestration

How to actually run the council once the Roster is confirmed (Phase 2). The goal is **independent**
adversarial reviews that are easy to synthesize — never a blended single voice, never the Workflow tool.

## Step 1 — Capability check

Determine how the seats will run:

- **Subagent tool available** (an Agent / Task–style tool that spawns independent subagents) → **parallel mode**.
- **No subagent tool** → **sequential-persona mode**.
- **Never use the Workflow tool** for this — it requires a special user opt-in and is the wrong primitive.
  This skill must run with the ordinary subagent tool, or degrade to role-play.
- **Model diversity (decorrelation).** Also detect what *model variety* the seats can run on and climb the
  highest available rung — cross-provider → cross-tier → evidence-diversity → single model. Full detection +
  rung guidance: [`model-diversity.md`](model-diversity.md). Always note the rung in the Roster and Verdict.

## Step 2a — Parallel mode (preferred)

Spawn **one subagent per seat**, all in a single batch so they run concurrently and independently. Give each
subagent the prompt scaffold below. Instruct each to **return only its structured block** (not prose for the
user). Then collect all blocks and proceed to synthesis (Phase 3).

Notes:
- Each subagent is blind to the others — useful, but mind the limit: if all seats run on the *same* model
  their errors are correlated, so blindness reduces anchoring but does **not** make agreement independent.
  Lower the correlation by **assigning seats to diverse models** per the ladder
  ([`model-diversity.md`](model-diversity.md)): route independence-critical seats (Skeptic first) to a foreign
  model when one is reachable, else spread seats across Claude tiers via the subagent `model` parameter
  (`opus`/`sonnet`/`haiku`/`fable`), and always give each seat its **own** web research so even same-model
  seats see different evidence.
- Allow each subagent to use **web research** if web tools are available; require citations or an explicit
  "low-confidence" label.
- If a seat needs the proposal documents, pass them inline in the prompt.

## Step 2b — Sequential-persona mode (fallback)

Role-play each seat **one at a time**, fully completing one before starting the next. Rules:
- **Strict persona** — write each seat purely from its lens; don't blend voices or hedge across seats.
- **Independence (imperfect by design)** — do **not** let a later seat read earlier seats' verdicts before
  forming its own; form each seat's objections from the proposal alone, then move on. Be honest that this is
  weaker than parallel mode: in one context window the model still conditions on its own prior tokens, so
  true independence can't be guaranteed. Prefer parallel mode whenever a subagent tool exists.
- **Same structured block** — every seat returns the identical return format, so synthesis is mechanical.
- Web research is optional here; if used, cite. Otherwise reason explicitly and label confidence.

## Per-seat prompt scaffold

Fill the `{...}` slots from the Roster and intake. Use verbatim for parallel subagents; follow the same
shape when role-playing in fallback mode.

```
You are {persona}. Your lens is {lens}. You sit on an adversarial council stress-testing the proposal
below so it doesn't fail later. Be rigorous, not contrarian — the goal is a stronger decision.

PROPOSAL & CONTEXT:
{1–2 sentence proposal}
{what's being challenged: whole idea / a decision / go-no-go}
{decision-maker profile: who, resources, constraints, risk appetite, reversibility}
{relevant facts, numbers, materials}
{ONLY for the Core-Assumption Skeptic: the named load-bearing assumption to attack = "{assumption}"}

YOUR TASK — produce, in this exact order:
1. Sharpest objection first — the single most dangerous problem you see, plainly.
2. 2–3 supporting challenges, each with EVIDENCE (a number, precedent, named comparable, or mechanism).
   If web tools are available, do quick research and cite. If you can't find evidence, write "low-confidence".
3. What would have to be TRUE — the specific conditions/proof under which your objection dissolves.
4. VERDICT — exactly one of: Proceed / Proceed-with-conditions / Reconsider — plus your single preferred
   alternative or modification.

RULES: stay inside your lens (grade YOUR surface, not the whole plan); bring evidence, not adjectives;
Proceed is a valid verdict if the proposal genuinely survives your lens. Return ONLY the structured block
below — it is data for synthesis, not a message to the user.

RETURN FORMAT:
Seat: {seat name}
Lens: {lens}
Verdict: <Proceed | Proceed-with-conditions | Reconsider>
Sharpest hit: <one line>
Supporting challenges:
- <challenge> (evidence: <...>)
- <challenge> (evidence: <...>)
What would make it true:
- <condition>
Preferred alternative: <one line>
```

## After the council returns

- Verify each seat actually stayed in its lens and brought evidence; if a seat returned vibes, re-run just
  that seat (parallel) or re-roleplay it (sequential) with a sharper brief.
- **Down-weight, don't up-weight, agreement.** Because every seat is the same model, treat cross-seat
  convergence as weak (correlated) evidence and a well-argued lone dissent as high-information. Flag the
  weakest-grounded claims and any citation that looks cherry-picked or hallucinated.
- Hand the full set of structured blocks to **Phase 3 — Synthesize** in `SKILL.md`. Do not show the user a
  raw dump of blocks; the deliverable is the synthesized Council Verdict — risks to verify, not a certificate.

## Cost / scope guardrails

- One subagent per seat — don't fan out more than the panel size.
- Keep web research light (each seat: a few targeted lookups, not a full report).
- If running many councils, prefer parallel mode; sequential mode is slower but fully portable.
