# challenge-panel

An adversarial **council** skill for pressure-testing a decision before you commit to it — a strategy, launch, investment, pivot, or personal bet.

It assembles a panel of expert "seats," each owning exactly one way the plan can fail, briefs each with the same adversarial mandate, then **synthesizes** their findings into a single verdict: the risks worth verifying, the conditions under which the idea survives, and an honest, updated recommendation.

Built as a skill for Claude / agent setups (point your agent at `SKILL.md`).

## Why it's different from "spin up five agents and trust the consensus"

- **The same-model caveat is built in.** If every seat is the same underlying model, they share the same blind spots — so their *agreement is weak evidence, not proof*. The skill treats convergence as a prompt to go verify, weights a well-argued lone dissent at least as heavily as a multi-seat echo, and decorrelates the seats across different models wherever the environment allows.
- **It asks before it argues.** A grounding gate forces it to surface what it's assuming and ask you for the facts you already hold — instead of inventing them and building confident, wrong advice on top.

## What it is — and isn't

It's a **thinking tool that surfaces risks**. It is **not ground truth.** Confirm its findings with real customers, experts, counsel, and data. A council that rubber-stamps and a council that reflexively kills are equally useless.

## How to use

1. Drop this folder into your agent's skills directory.
2. Invoke it on a decision and answer its grounding questions.
3. Read the synthesized verdict as a list of things to *verify*, not as a final answer.

`SKILL.md` is the entry point; `references/` holds the seat library, panel-selection logic, orchestration, model-diversity guidance, and evaluation rubric.

## Status

v1 — shared as-is and still evolving. Feedback and PRs welcome.

## License

MIT — see [LICENSE](LICENSE).
