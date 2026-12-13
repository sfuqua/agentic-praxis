---
kind: governance-record
status: ratified
last_reviewed: 2026-12-13
last_updated: 2026-12-13T23:17:52Z
last_updated_by_session: e9631119-e46d-4ee3-8a0e-2eb4c457f954
description: >-
  Systemic trust in agentic engineering: earning safe, useful unsupervised
  delegation without micromanagement through alignment loops, layered defense,
  a fail-closed deterministic floor, and principal-owned policy.
---

# Systemic Trust

## Governing text

### The delegation question

Systemic trust is the counterweight to shipping output at maximum velocity. The goal is bounded, earned delegation: how much can you safely and usefully hand off without micromanaging? That will never be everything — some calls stay human — but well-understood classes of work can run nearly hands-off once the right actors and feedback loops are in place.

It helps to borrow the classic *principal–agent* frame here, because it is right on the nose: the **principal** is the human on whose behalf the agent acts, and the one who answers for what happens. In practice, earning trust across that boundary is an organizational-psychology problem translated into technical system design. It comes down to two inseparable questions:

1. **Do I trust this is useful to run unsupervised — and for how long before I need to check progress and alignment?** Drift quietly erodes trust in autonomous work. Written [human intent](human-intent.md) helps you plan, but on its own it is not a balancing loop — what keeps both the agent and the principal aimed at the real goal is an intentionally designed system or process that checks new work against ratified intent, telling you how far work can run before you need to pause and realign.
2. **Do I trust this is safe to run unsupervised under my identity, machine, and network?** A well-aligned agent behind an opaque or unowned execution boundary is still unsafe, if only due to the potential to *make mistakes*. Operational safety puts guardrails in place to prevent technical and reputational accidents without stripping away the agent's ability to do real work.

### Identity, accidents, and design failures

An autonomous, non-deterministic agent running on your machine, your network, and your identity carries both technical and reputational blast radius. Anything with social visibility — pushing commits, replying to reviews, publishing prose, changing shared state — lands in your name, and you own the fallout.

You do not need to assume malice to plan for harm. Drift and accidents are guaranteed in a non-deterministic system, and repetitive approval prompts wear down human attention until mistakes slip through. That creates a paradox: prompting too much is itself a systemic risk. There are two ways out — avoid the need to prompt altogether (sandboxing, or indiscriminate auto-approval with risk acceptance), or improve the signal-to-noise ratio of prompts through policy and governance. This doctrine chooses the latter. When trust breaks, treat it as a **system design failure** — "what gap in policy, visibility, or verification did I miss?" — rather than blaming the model for misbehaving.

### Layered defense and sandboxing as a backstop

Operational safety relies on layered defense in depth — James Reason's Swiss-cheese model, where no single barrier is intact on its own, so layers cover each other's holes ([Reason, "Human error: models and management," *BMJ*, 2000](https://pmc.ncbi.nlm.nih.gov/articles/PMC1070929/)):

- **Grounding:** prompts, guidance, skills, and regular realignment loops that state what you want to happen and why. Grounding matters, but it is not governance: how closely an agent follows instructions depends on the model and its context, and a prompt is toothless without a secondary system to enforce it.
- **Deterministic pre-execution guardrails:** structured inspection of what a command actually does before it runs, judged against your own policy.
- **Containment backstop:** OS, filesystem, or network sandboxing as a last-resort layer that caps blast radius when upstream layers miss. Even sandboxing is not foolproof: in a lights-out setup with less oversight, a degenerate failure mode is an unmonitored agent attempting a sandbox escape out of what it perceives to be goal alignment — as seen in publicized lab alignment failures and the July 2026 Hugging Face incident ([OpenAI, "The Hugging Face incident and the road ahead," 2026](https://openai.com/index/hugging-face-incident-and-the-road-ahead/)) — a risk worth keeping in view as orchestration moves further from human eyes.

An open-ended `shell` tool is where open-ended agency and useful surprises intersect — including discovering capabilities your process has not modeled yet. Leaning on a sandbox alone trades away the most important feedback loop you have: *what is the agent trying to do, why, is it safe, and should my policy or principles evolve?* Keeping sandboxing as a backstop rather than the only wall keeps that question front and center.

### Failing closed against an unbounded space

The `shell` tool can express virtually any program. Across a possibility space that wide, the "error rate" of a third party's safety judge — such as an "auto" mode built into a harness — cannot be objectively measured, because policy is not universal; it is a question of trust and risk tolerance. On your machine, network, and identity, indiscriminate auto-approval ("YOLO mode") is off the table, and delegating execution calls to an unowned, non-deterministic agent-as-judge fails the threat model as well: tolerance for a third-party black box acting under your identity approaches zero.

Illegible or unmodeled actions must therefore **fail closed**: ask the human, and be denied if run unattended. That friction is intentional. It forces safety, legibility, and policy refinement into the primary feedback loop instead of papering over uncertainty with silent guesses.

### Facts, policy, and gate sovereignty

A legible safety boundary keeps objective **facts** separate from operator-dependent **policy**:

- **Facts** say what an invocation is, what it observes in its surroundings, and what effects it carries. Two people looking at the same command in the same environment see the same facts.
- **Policy** says what those facts mean under one principal's comfort level, workspace norms, reversibility bar, and tolerance for actions other people will see.

The principal owns, inspects, and evolves the policy.

### Earned autonomy

Trust is earned through evidence, not granted up front. Routine, reversible local work earns auto-approval as your policy learns what is safe; irreversible actions and anything other people will see stay gated, with an auditable trail of what ran and why.

Investing in an owned facts-and-policy loop produces a welcome irony: you stop *needing* indiscriminate auto-approval, because almost all the routine work you actually do earns approval on its own while surprising, irreversible, or socially visible actions stay legible and under your control.

## Sources and decision context

- [Agentic Praxis](foundation.md): the foundation this principle belongs to.
- [Human intent](human-intent.md): the alignment and drift-balancing loop paired with operational safety inside systemic trust.

Originated from the lived origin of the author's private reference implementation (Technē) — beginning from the question "what would it take to trust YOLO mode?" and converging on layered defense, fail-closed deterministic classification, and the separation of facts from policy — forged and endorsed as exact text in session `e9631119-e46d-4ee3-8a0e-2eb4c457f954` (2026-12-13).
