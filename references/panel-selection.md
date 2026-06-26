# Panel Selection

How to choose the right ~5 seats for a given project so the council attacks **different** load-bearing
surfaces. Seat definitions live in [`seat-library.md`](seat-library.md).

## Selection algorithm

1. **Seat the Core-Assumption Skeptic.** Always. Brief it against the *named* load-bearing assumption from
   intake. (If the user can't name it, infer and confirm it first — this is the most important input.)
2. **Add the almost-always seats.** Customer/Demand and Unit-Economics, for anything commercial. For a
   purely personal/non-commercial bet, swap Unit-Economics → Personal/Opportunity-Cost.
3. **Add archetype seats** (~2) from the matrix below, based on intake signals.
4. **Dedupe by ANGLE, not name.** If two seats would ask functionally the same question, drop the weaker fit
   and pull the next highest-leverage bench seat for this project.
5. **Right-size the panel.** Default 5. Drop to 3 for narrow/personal/reversible decisions; go to 6 (rarely 7)
   for regulated, capital-intensive, or irreversible high-stakes bets. **Justify the size in the Roster.**
   Never auto-pad to a magic number.

## Archetype → recommended additional seats

| Project archetype | Add these seats | Why |
|---|---|---|
| Regulated / health / fintech / govtech | **Risk-Legal + Domain Insider** | Compliance is often the real kill-shot; insiders know the licensing traps. |
| Consumer product / app | **Customer/Demand + Distribution** | Consumer dies on absent demand and unaffordable reach. |
| Deep-tech / AI / hard-science | **Technology-&-Moat + Timing** | Feasibility and durability of the edge + whether the world is ready. |
| Market entry / roll-up / expansion | **Competition + Domain Insider** | You're entering someone's turf; insiders + rivals expose it. |
| Marketplace / network business | **Competition + Customer/Demand** | Frame BOTH sides (supply and demand) and the cold-start. |
| Career / personal / life bet | **Execution + Personal/Opportunity-Cost** | Can you do it, and is it worth what you give up. |
| Capital-intensive / hardware / biotech | **Financier + Technology** | Funding the gap to proof + can it actually be built. |
| Content / media / creator | **Distribution + Timing** | Reach and the window are the game. |
| Internal initiative / org change | **Execution + Ethics** | Org capacity + second-order incentive effects. |
| B2B SaaS / tooling | **Customer/Demand + Competition** | Buyer urgency + incumbent response. |
| Services business (agency, ops) | **Domain Insider + Execution** | Key-person and delivery realities dominate. |

For mixed projects, take the union of the matching rows, then dedupe by angle and right-size.

## Dedupe-by-angle: worked examples

**Example A — "AI bookkeeping rollup" (deep-tech + regulated + market entry).**
Naive union → Technology, Timing, Risk-Legal, Domain Insider, Competition, + core three = 8 seats, several
overlapping. Dedupe:
- Technology-&-Moat and Core-Assumption Skeptic would both attack "is the AI edge real?" → keep the Skeptic
  aimed at the specific assumption, let Technology grade feasibility/accuracy only.
- Competition and Domain Insider both touch "PE is here" → fold the consolidation point into Competition;
  point Domain Insider at operational/credential gotchas.
Result (6, justified by regulated + capital stakes): Core-Assumption Skeptic · Unit-Economics · Domain
Insider · Risk-Legal · Technology-&-Moat · Competition.

**Example B — "Quit my job to buy a small agency" (career + services business).**
Union → Execution, Personal/Opportunity-Cost, Domain Insider + core (Skeptic, Customer/Demand,
Unit-Economics). That's 6 but Customer/Demand and Domain Insider partly overlap on "will clients stay?" →
keep Domain Insider on retention/key-person, narrow Customer/Demand to new-business demand, OR drop to a lean
5 by merging into Domain Insider. Result (5): Core-Assumption Skeptic · Personal/Opportunity-Cost ·
Unit-Economics · Domain Insider · Execution.

**Example C — "Launch a free consumer habit app" (consumer + early/reversible).**
Reversible, low capital → lean panel of 3–4. Result (4): Core-Assumption Skeptic (aimed at "people will form
the habit") · Customer/Demand · Distribution · Timing. No Risk-Legal or Financier — they don't own a real
failure surface here, so don't seat them.

## Panel-size guidance

| Size | When |
|---|---|
| **3** | Narrow scope, reversible, personal, or early exploration. |
| **5** (default) | A normal commercial bet with several distinct failure surfaces. |
| **6** | Regulated, capital-intensive, or irreversible — extra compliance/financing surface to cover. |
| **7** (rare) | Genuinely multi-domain, high-stakes, hard-to-reverse bets only. |

If you find yourself adding a seat just to hit a number, stop — that's the "fixed-N" pitfall. Coverage of
distinct surfaces beats headcount every time.
