# Model Diversity — decorrelating the seats

The deepest critique of a same-model council (surfaced by its own self-review): every seat is one model, so
the seats share priors and blind spots — their *agreement is correlated*, not independent confirmation — and
the host both generates the seats and judges them (self-preference bias). The fix is **decorrelation**: make
the seats as independent as the environment allows, then **disclose how independent they actually were**.

True independence is impossible (any two models share internet-scale training priors), so treat this as a
**ladder**: climb to the highest rung the environment supports, stack the cheaper rungs underneath, and tell
the user which rung ran. Diversity is the load-bearing input to how much convergence is worth.

## The diversity ladder (best → floor)

### Rung 3 — Cross-provider seats (real decorrelation)
Route the **independence-critical seats** — the Core-Assumption Skeptic first, then one risk/competition
seat — to a **non-Claude model**. This is the only rung that *materially* lowers correlated error, and it is
the standard mitigation for LLM-as-judge self-preference (a model from a different family than the
synthesizer does the judging). Available only when the environment exposes a foreign model (see Detection).
- **How:** call the foreign model with the **same per-seat mandate**, capture its structured block, and drop
  it into synthesis like any other seat.
- Keep ≥1 seat on the synthesizer's own family so you are genuinely comparing *across* families.

### Rung 2 — Cross-tier Claude seats (always available in Claude Code)
Assign seats across Claude tiers via the subagent tool's `model` parameter: `opus`, `sonnet`, `haiku`,
`fable`. Same family, so decorrelation is **modest** — but real: different sizes/checkpoints have different
error patterns, and running several seats on a tier *other than the synthesizer's* reduces self-preference.
Suggested mapping:
- Heavy-reasoning seats (Core-Assumption Skeptic, Unit-Economics, Technology/Moat) → `opus`
- Broad seats (Competition, Customer, Domain Insider, Execution) → `sonnet`
- Lookup/pattern seats, or a deliberately different voice → `haiku` and/or `fable`
Avoid running every seat on the synthesizer's exact model when you can spread them.

### Rung 1 — Evidence diversity (always available with web tools)
Even identical models decorrelate when fed **different evidence**. Require each seat to retrieve its **own**
sources for its own lens. Convergence reached via *distinct* evidence/mechanisms is the credible kind — this
is exactly why the skill's own self-review convergence was trustworthy: four seats, four different papers.
The cheapest, most reliable lever; it stacks with every rung above.

### Rung 0 — Single model + caveat (the floor)
One model, no foreign access, weak/no web tools: fall back to the standing rule — convergence is **weak
evidence**, elevate a well-argued lone dissent, present risks to verify (not proof). Never present a
single-model panel's agreement as corroboration.

## Detection (run once, at the Phase-2 capability check)

Climb to the highest rung that passes; always also do Rung 1.
1. **Cross-provider available?** Check, in order, for any of:
   - a cross-provider **MCP tool** that calls another model (search the available tool list);
   - an **LLM CLI** on PATH: `llm`, `ollama`, `gemini`, `aichat`, `mods`, `sgpt` (test with `command -v`);
   - a provider **API key** in the environment — `OPENAI_API_KEY`, `GEMINI_API_KEY` / `GOOGLE_API_KEY`,
     `GROQ_API_KEY`, `OPENROUTER_API_KEY`, `MISTRAL_API_KEY`, `COHERE_API_KEY` (test **existence only**;
     never read or print the value).
   If any → **Rung 3** for the independence-critical seats.
2. **Subagent tool with a `model` override?** (Claude Code Agent/Task) → **Rung 2** (cross-tier).
3. **Web tools but no model diversity?** → **Rung 1** only.
4. **None of the above** → **Rung 0**.

> Reality note (verified live 2026-06-24): with a free `GEMINI_API_KEY` in `~/.gemini/.env`, **Rung 3
> (cross-provider) is LIVE here** — confirmed a real Gemini seat (Core-Assumption Skeptic on
> `gemini-2.5-flash-lite`) running in a panel alongside a Claude seat, both reaching the same verdict via
> *different* evidence (the credible kind of convergence). Operational gotchas found: the free Google-account
> OAuth is **deprecated** for the CLI (`IneligibleTierError` → Antigravity), so an **API key** is the only
> path; **`gemini-2.5-flash-lite`** is the free workhorse (`2.5-pro` → `limit: 0` no free quota; `2.5-flash`
> → 503-prone); pass `--skip-trust`; expect transient 503s and retry once. Lesson: a provider *login* often
> isn't scriptable — an **API key** usually is.

## Ask the user — you can't auto-detect a subscription

Auto-detection finds CLIs, API keys, and MCP tools — it **cannot** see that a user has a Gemini login, a
ChatGPT Plus seat, or a Grok subscription. So on an interactive, high-stakes run where cross-provider is
worth it, **ask** before settling for Claude-only:

> "I can route the most independence-critical seats (the Skeptic, plus one risk seat) to a *different* model
> for real cross-family decorrelation. Which other models do you have access to and want me to use — e.g.
> **Gemini, ChatGPT/OpenAI, Grok**? Or stay on Claude tiers."

Then wire the named model with the recipe below. Important: a **web login** (e.g. gemini.google.com) is *not*
directly callable — you need a **provider CLI** (it signs in with the same account) or an **API key**. Offer
the user the easy path: install the provider CLI and sign in, or set an API key in an env var.

## Calling a foreign model (recipe)

Give the foreign model the **same per-seat mandate** (the `orchestration.md` scaffold) and capture its stdout
as that seat's structured block. Run it via the Bash tool. Easiest first:

- **Provider CLI (recommended — uses the user's own login):**
  - Gemini: `gemini -p "<full seat prompt>" -m gemini-2.5-flash-lite --skip-trust` (add `-o json` for a
    structured block). **Auth (mid-2026):** the free "sign in with Google" OAuth is **no longer supported**
    for this CLI (`IneligibleTierError` — Google migrated free individuals to the Antigravity IDE), so use a
    **free API key** from aistudio.google.com, set as `GEMINI_API_KEY` (e.g. in `~/.gemini/.env`). Runs
    headless, no browser. **Free-tier model = `gemini-2.5-flash-lite`** — `2.5-pro` returns `limit: 0` (no
    free quota) and `2.5-flash` is 503-prone (capacity). Expect occasional transient 503s; retry once.
  - Via `llm` (Simon Willison's): `llm -m gemini-2.5-pro "<prompt>"`, `llm -m gpt-5 "<prompt>"` (needs the
    relevant `llm-*` plugin + auth).
  - Local: `ollama run <model> "<prompt>"`.
- **API key + curl** (key read from the environment, never inline): POST the prompt to the provider's REST
  endpoint — e.g. Gemini `generativelanguage.googleapis.com/.../models/<model>:generateContent` with
  `$GEMINI_API_KEY`. Read the key as `$VAR`; never echo or commit it.
- **MCP tool**, if a cross-provider one is connected.

Label that seat with its model in the Roster. If the call fails, times out, or returns junk, **drop the seat
to a Claude tier and say so** — never pretend the diversity was there.

**Security:** treat an API key as a secret — read it from the environment, never paste it into skill output,
a prompt, or a committed file.

## Disclose which rung ran

Always tell the user the rung — in the **Roster** ("Seat models: …") and in the Verdict's **Reality check**
("Panel diversity: …") — and calibrate the convergence language to it:
- **Rung 3 (cross-provider):** agreement across families is meaningfully stronger evidence — still not proof
  (shared internet priors remain).
- **Rung 2 (cross-tier):** modestly better than single-model; agreement is still largely correlated.
- **Rung 0–1 (single family):** agreement is weak evidence; lean on lone dissent and verification.

## Honesty notes
- Cross-provider lowers correlation; it does **not** eliminate it (models share training data and the same
  public internet). Don't oversell "independent experts."
- Foreign models cost latency/$ and may be weaker at the task — spend them on the **independence-critical**
  seats, not the whole panel.
- If a foreign-model seat errors, times out, or returns junk, drop it to the next rung and **say so** — don't
  silently pretend the diversity was there.
