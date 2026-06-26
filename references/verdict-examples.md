# Verdict Examples

A full worked **Council Verdict** (good) and a full **anti-pattern** run, so the synthesis quality bar is
concrete. The good example is dogfooded from a real session.

---

## Good example — full Council Verdict

**Intake.** Proposal: *"Buy a retiring owner's bookkeeping/accounting practice for ~$150–250K (mostly seller
financed) and scale it with AI; I'd quit my VP job to run it full-time on under $100K cash."* Challenged:
the whole thesis (go/no-go). Load-bearing assumption: *"a non-accountant can retain the clients and use AI to
expand margin faster than fees compress."* Profile: technical product exec, no accounting credential,
first-time buyer, big comp to walk away from. Archetype: market entry + regulated + career bet.

**Roster (5):** Core-Assumption Skeptic (aimed at the retention+margin assumption) · Unit-Economics (deal
math vs. a livable wage) · Domain Insider (accounting practice realities) · Risk-Legal (licensing + data) ·
Competition (PE roll-ups). Confirmed by user.

```markdown
# Council Verdict — Buy & AI-scale a boomer bookkeeping practice (quit VP job, <$100K cash)

## Verdict at a glance
| Seat | Lens | Verdict | Sharpest hit |
|------|------|---------|--------------|
| Core-Assumption Skeptic | Load-bearing belief | Reconsider | Trust doesn't transfer to a non-credentialed outsider — the asset is the relationship. |
| Unit-Economics | Deal math | Reconsider | DSCR <1.0 after a livable salary; ~$500–600K comp sacrifice over 3 yrs. |
| Domain Insider | Practice reality | Reconsider | 40–60% of "bookkeeping" revenue is tax/attest behind a license you lack. |
| Risk-Legal | Compliance | Reconsider | Client PII → commodity LLM APIs is a live GLBA/FTC Safeguards violation. |
| Competition | Market dynamics | Proceed-with-conditions | "Exit to a roll-up" is circular — they're also your competition bidding up entry. |

**Overall verdict:** Reconsider (as framed) → Proceed-with-conditions only on a narrowed thesis.

## Cross-checked risks (raised by >=2 seats — prioritize, don't certify)
> Same-model panel: agreement is partly shared prior, not independent proof. What makes these credible is
> that the seats brought *distinct* evidence per lens — verify the load-bearing one first.
1. **Client trust won't transfer to a non-credentialed buyer** — Skeptic + Domain Insider + Unit-Economics
   all land here: 20–40% attrition turns a 2.5–3x deal into a 4.5x deal on retained earnings. Evidence:
   AICPA post-sale retention averages 75–80% for *credentialed* successors; outsider transfers are the
   adverse tail.
2. **The income math is broken for this buyer** — Unit-Economics + (implicitly) the career lens: after debt
   service and a livable salary, year-1 take-home is deeply negative vs. a $300K+ package.
3. **Credential gap is structural, not staffable** — Domain Insider + Risk-Legal: "retain the EA" stacks a
   second key-person risk on top of the first; lose the credential and 40–60% of revenue is legally suspended.

## What survived (and the conditions that neutralize live objections)
- Survived: the underlying attraction of recurring, sticky B2B revenue + AI margin is real — but only in a
  form that doesn't depend on a credential the buyer lacks.
- For this to be a good bet, these must become TRUE:
  - [ ] Practice is genuinely bookkeeping-only, tax/attest <15% of revenue (verify via 24-mo revenue by service line).
  - [ ] Seller stays 6–12 months, paid, with joint client intros; earnout tied to 12-mo retention.
  - [ ] A retained credentialed person under a multi-year contract, OR the buyer acquires the credential.
  - [ ] WISP + vendor data agreements in place before any client data touches an LLM.

## Consensus vs. disagreement
- **Consensus:** four of five seats said Reconsider as framed.
- **Disagreement:** Competition was milder (Proceed-with-conditions) but only by killing the "exit to a
  roll-up" return driver. For a first-time, under-capitalized, non-credentialed buyer, weight the Skeptic +
  Domain Insider + Unit-Economics convergence heaviest.

## Reality check (do NOT act on this verdict alone)
- **Confidence:** Medium — retention/attrition and credential-scope claims rest on named sources; the deal
  multiples are illustrative, not a quote on a specific practice.
- **Weakest-grounded claims (verify first):** the 20–40% attrition range and the 40–60% tax/attest share —
  both vary widely by practice.
- **Confirm with reality:** pull the target's 24-month revenue by service line; talk to two owners who sold
  a practice to a non-credentialed buyer; get a CPA's read on licensing scope in your state.

## Updated recommendation
- Original thesis: buy any cheap retiring bookkeeping practice, bolt on AI, flip to a roll-up.
- After the council: **do not** buy the generalist version. If pursuing bookkeeping at all, narrow to a
  niche, advisory-positioned, properly-credentialed, earnout-protected deal. Otherwise pivot to a category
  where the buyer's own expertise IS the moat (e.g., a performance-marketing agency) — which removes the
  credential, trust-transfer, and compliance kill-shots at once.

## Next steps
1. Pressure-test the narrowed bookkeeping thesis vs. the pivot with a focused go/no-go.
2. If pivoting, build the buy box + deal model for the alternative category.
3. Re-run this council on the chosen path before signing an LOI.
```

**Why this is a good run:** five distinct angles; evidence not vibes; the seats brought *distinct* evidence
per lens (so the overlap is credible signal, not one prior echoed five times); the synthesis treated
agreement as risks-to-verify, *changed the recommendation*, and produced verifiable conditions plus a
reality check — not five opinions in a pile.

---

## Anti-pattern example — what a bad run looks like

**Prompt:** *"Validate my idea — an app that uses AI to plan your meals."*

**What the bad agent does:**
- Skips intake; never names a load-bearing assumption; never asks about the decision-maker or stakes.
- Picks a fixed 5 generic "business experts" with no Core-Assumption Skeptic.
- All five essentially ask the same question — *"is there demand and can you monetize?"* (same angle, 5×).
- Each replies with vibes: "Huge market! People love convenience! AI is hot right now! Monetize with a
  subscription!" — no numbers, no precedents, no mechanism.
- No verdicts, no convergence analysis. Ends with: *"Overall, this looks very promising — go for it!"*

**Why it fails every guardrail:**
- **Same-angle stacking** — one lens wearing five hats; zero coverage of feasibility, retention,
  distribution, timing, or competition (a brutal space: every big tech meal-planner and recipe app already
  ships this).
- **Sycophantic experts** — flattery instead of the sharpest objection.
- **No Core-Assumption seat** — the load-bearing belief ("people will keep using an AI meal planner past
  week 2" — a notorious retention graveyard) is never attacked.
- **No synthesis** — a pile of enthusiasm, no kill-shots, no conditions, no honest verdict.
- **No evidence** — "AI is hot" is not a why-now thesis.

**The fix is the skill run correctly:** intake → name the retention assumption → seat Core-Assumption
Skeptic + Customer/Demand + Distribution + Competition + Timing → each brings evidence (habit-app week-4
retention base rates, incumbent feature parity, CAC for consumer health apps) → synthesize the cross-checked
risks and an honest verdict that likely reads "Reconsider — differentiate or pick a wedge, because retention
and incumbents are the graveyard here."
