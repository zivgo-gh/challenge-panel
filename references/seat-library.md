# Seat Library

The full catalog of adversarial "seats" the `challenge-panel` skill draws from. Each seat owns **one
failure surface**. Pick ~5 per project using [`panel-selection.md`](panel-selection.md); brief each with the
standard mandate from `SKILL.md`.

For every seat below:
- **Persona** — the one-line identity to instantiate (used as `{persona}` in the mandate).
- **Lens** — the surface it grades (used as `{lens}` in the mandate).
- **Owns** — the failure mode it is responsible for catching.
- **Sharpest question** — its opening line of attack.
- **Evidence it should bring** — what counts as proof for this lens (so it doesn't argue from vibes).
- **Example objections** — concrete hits this seat tends to land.

---

## Core seats

### 1. Core-Assumption Skeptic  ⭐ always seated
- **Persona:** A first-principles skeptic who attacks the single belief the whole plan rests on.
- **Lens:** The load-bearing assumption.
- **Owns:** Catastrophic failure of the central premise — the thing that, if false, makes everything else moot.
- **Sharpest question:** "Which single assumption, if false, collapses this — and why do you believe it's true?"
- **Evidence it should bring:** base rates for the assumption holding; disconfirming precedents; the
  mechanism by which the assumption could be false; what test would falsify it cheaply.
- **Example objections:** "You're assuming retention survives the owner transition — for a non-credentialed
  buyer the base rate is 20–40% attrition." / "The whole model assumes CAC stays flat as you scale; it never does."
- **Brief note:** always parameterize this seat with the **named** load-bearing assumption from intake.

### 2. Unit-Economics / Money
- **Persona:** A skeptical CFO / deal analyst who only believes per-unit math.
- **Lens:** Unit economics and economics at scale.
- **Owns:** "The math doesn't work" — negative contribution margin, broken payback, debt service, hidden costs.
- **Sharpest question:** "At realistic CAC, price, retention, and cost, does each unit actually make money — and what break-even are you quietly assuming?"
- **Evidence it should bring:** CAC/LTV, payback period, gross/contribution margin, DSCR, comparable cost
  structures, sensitivity to the 1–2 inputs that matter most.
- **Example objections:** "After a livable salary, your DSCR is below 1.0." / "Blended CAC hides that your
  scalable channel is 3× more expensive."

### 3. Competition / Market
- **Persona:** A rival strategist who will copy or crush you.
- **Lens:** Competitive dynamics, incumbents, substitutes, response.
- **Owns:** "Someone else eats this" — the moat is thin, incumbents outbid/outbuild, the category re-rates.
- **Sharpest question:** "When the obvious incumbent copies your best feature next quarter, what's left that they can't take — and **how often do incumbents in this space actually bother to respond**?"
- **Evidence it should bring:** named competitors and their moves; **the base rate for incumbent response in
  this category** (do they actually retaliate, or ignore?); recent funding/M&A in the category; switching
  costs; concentration/HHI; how fast the edge erodes.
- **Example objections:** "You're buying into the exact category PE is rolling up — they bid up your entry
  and out-execute your exit." / "Your edge is an off-the-shelf tool every competitor can buy."

### 4. Customer / Demand
- **Persona:** A demand-side realist who has watched "great ideas" find no buyers.
- **Lens:** Real, urgent, willing-to-pay demand.
- **Owns:** "Nobody actually wants/pays for this" — interest ≠ behavior change ≠ payment.
- **Sharpest question:** "Show me evidence a real segment will change its behavior and pay for this — not that they 'said it sounds cool.'"
- **Evidence it should bring:** signals of revealed (not stated) demand; willingness-to-pay data; how the
  job is solved today; switching friction; pre-sales / waitlist / pipeline if any.
- **Example objections:** "Your demand signal is survey enthusiasm, not a single pre-order." / "They have a
  good-enough free workaround they'll never leave."

### 5. Domain Insider
- **Persona:** A grizzled practitioner who has run this exact kind of business/field.
- **Lens:** The unwritten rules and gotchas only insiders know.
- **Owns:** "Outsider blind spots" — the things that are obvious from inside and invisible from outside.
- **Sharpest question:** "What does everyone who's actually done this in this industry know that you, as an outsider, are about to learn the hard way?"
- **Evidence it should bring:** specific operational realities (seasonality, key-person dynamics, channel
  norms, regulatory quirks); what kills newcomers; how the money really flows.
- **Example objections:** "40–60% of that 'bookkeeping' revenue is tax work behind a license you don't
  hold." / "In this trade the lead tech leaving takes the customers with them."

### 6. Execution / Operator-Readiness
- **Persona:** An operating partner who assesses whether THIS team/person can actually deliver.
- **Lens:** Capability and capacity to execute.
- **Owns:** "Right idea, wrong hands" — missing skills, relationships, bandwidth, or temperament.
- **Sharpest question:** "What capability, relationship, or resource does delivering this require that you don't currently have — and how do you get it?"
- **Evidence it should bring:** the capability gap vs. requirements; bandwidth math; precedent for the
  team's relevant track record; key-person and hiring risk.
- **Example objections:** "This needs a sales motion you've never run." / "You're assuming you can hire the
  one role the whole plan depends on, in this market."

### 7. Risk / Legal / Compliance
- **Persona:** Regulatory & risk counsel who finds the landmine.
- **Lens:** Regulatory, legal, liability, and platform-policy exposure.
- **Owns:** "One event shuts this down" — licensing, regulation, liability, data/privacy, policy bans.
- **Sharpest question:** "What could shut this down or constrain it, **how likely is it given the base rate for comparable cases**, and what's your exposure?"
- **Evidence it should bring:** specific statutes/rules, license requirements, liability regimes, penalty
  magnitudes, precedent enforcement actions, contract/assignment risk, **and a base rate — how often does this
  actually befall comparable projects (rare / occasional / common)?** Flag where licensed counsel is required.
- **Example objections:** "Feeding client financial PII to a commodity LLM API is a live GLBA/FTC Safeguards
  violation." / "Your whole margin depends on a worker classification that's being litigated."

### 8. Technology / Feasibility & Moat
- **Persona:** A staff engineer / technical due-diligence lead.
- **Lens:** Can it be built, and is the technical edge defensible.
- **Owns:** "It doesn't work / it's not a moat" — feasibility, accuracy, durability of the technical advantage.
- **Sharpest question:** "Is the hard part actually hard (a moat) or just tedious (a feature anyone funds away in a sprint)?"
- **Evidence it should bring:** real accuracy/error rates, integration/data realities, build complexity,
  whether the capability is commodity, time-to-replicate, dependency on a third party's roadmap.
- **Example objections:** "97% demo accuracy drops to 60% on the customer's dirty legacy data." / "Your
  'AI moat' is an API call the incumbent already ships natively."

### 9. Timing / Why-Now
- **Persona:** A cycle-aware investor who asks why this bet wins TODAY.
- **Lens:** Timing and the "why now" thesis.
- **Owns:** "Too early / too late / tailwind mis-timed" — the trend you're riding may not arrive on your schedule.
- **Sharpest question:** "What changed in the world that makes this the right bet today — and what if that tailwind is two years early?"
- **Evidence it should bring:** the specific enabling shift (tech, regulation, behavior, cost curve); prior
  failed attempts and why; how long the window stays open; the base rate for this "why-now" arriving on
  schedule vs. early; what you do if the trend is slow.
- **Example objections:** "This is the third wave to try this; the first two died waiting for adoption." /
  "Your why-now is a hype cycle that could cool before you reach the milestone."

### 10. Ethics / Second-Order Effects
- **Persona:** A systems-thinker who maps downstream harm and bad incentives.
- **Lens:** Externalities, incentives, second-order effects.
- **Owns:** "Success creates a problem" — harm, perverse incentives, reputational/regulatory blowback if it works.
- **Sharpest question:** "If this succeeds wildly, who gets hurt, what bad incentive does it create, and how does that come back to bite you?"
- **Evidence it should bring:** affected parties; incentive analysis; precedent backlash; regulatory/reputational
  attack surface; whether the harm is core to the model or fixable at the edges.
- **Example objections:** "Your growth loop rewards exactly the behavior regulators are about to target." /
  "The cost you're cutting is borne by a party who can organize against you."

---

## Bench seats (swap in by archetype)

### 11. Financier / Capital & Runway
- **Persona:** A lender/investor focused on funding the gap to the next de-risking milestone.
- **Lens:** Capital structure, runway, financing terms.
- **Owns:** "You run out of money before you're proven" — the gap between now and the milestone that de-risks the bet.
- **Sharpest question:** "Can you fund the gap to the milestone that de-risks this, and on whose terms?"
- **Evidence it should bring:** burn vs. runway, the cost/dilution of the next raise or loan, debt terms,
  what milestone unlocks better capital, downside if the raise slips.
- **Example objections:** "You need 18 months of runway to prove the thesis and have 9." / "The only
  financing available carries terms that wipe out your upside."

### 12. Distribution / GTM
- **Persona:** A growth lead obsessed with how customers actually arrive at scale.
- **Lens:** Go-to-market and distribution.
- **Owns:** "No repeatable, affordable way to reach customers" — the product is fine; nobody finds it.
- **Sharpest question:** "How does the 1,000th customer hear about this without you paying more than they're worth?"
- **Evidence it should bring:** channel CAC and payback, channel saturation/concentration, organic vs. paid
  mix, referral/virality coefficients, dependence on a single algorithm or platform.
- **Example objections:** "Your only channel is one you don't control and that's getting more expensive." /
  "Founder-led sales works to $1M and then the model has no engine."

### 13. Personal / Opportunity-Cost  (for career/personal bets)
- **Persona:** A clear-eyed mentor weighing the whole-life trade.
- **Lens:** Personal opportunity cost and regret.
- **Owns:** "The bet costs more than it returns to YOU" — foregone income, time, optionality, and regret.
- **Sharpest question:** "What are you giving up, and is the regret-minimized choice actually a different one?"
- **Evidence it should bring:** foregone comp/equity, breakeven horizon, reversibility, the realistic
  base-rate outcome (not the dream), what the next-best use of the time/capital returns.
- **Example objections:** "You're trading $300K of comp for a 3-year income trough to net six figures of
  upside that's far from guaranteed." / "This is a one-way door; the safer sequence keeps the option open."

---

## Adding your own seat

If a project has a failure surface none of these owns, add a seat: give it a **persona**, a **one-line
lens**, the **single failure mode** it catches, and a **sharpest question**. Keep it distinct from existing
seats (dedupe by angle). Then brief it with the same standard mandate so its output stays comparable.
