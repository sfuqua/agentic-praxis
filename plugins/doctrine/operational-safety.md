---
kind: governance-record
status: ratified
last_reviewed: 2026-12-13
last_updated: 2026-12-13T23:17:52Z
last_updated_by_session: e9631119-e46d-4ee3-8a0e-2eb4c457f954
description: >-
  Operational safety as a pillar of systemic trust: identity and reputational
  blast radius, layered defense with sandboxing as a backstop, fail-closed
  deterministic guardrails, and principal-owned policy.
---

# Operational Safety

## Governing text

### Identity, accidents, and the friction flywheel

An autonomous, non-deterministic agent running on the principal's machine, network, and identity carries both technical and reputational blast radius. Anything with social visibility — pushing commits, replying to reviews, publishing prose, changing shared state — lands in the principal's name, and the principal owns the fallout.

Planning for harm does not require assuming malice. Drift and accidents are inevitable in a non-deterministic system, and repetitive approval prompts wear down human attention until mistakes slip through. That creates a real tension: prompting too much is itself a systemic risk. Easy outs exist — relying on a sandbox alone, or outsourcing execution judgment to indiscriminate auto-approval or opaque reviewers — but skipping early friction prevents the policy flywheel from ever starting, leaving the system in a failure mode the principal may not even notice. This doctrine embraces early friction as a necessary ignition cost worth paying: it builds a kaizen habit — find the next recurring prompt, improve the policy, and repeat until the wheel turns smoothly. When trust breaks, the break is treated as a **system design failure** — asking what gap in policy, visibility, or verification was missed — rather than blaming the model for misbehaving.

### Layered defense and sandboxing as a backstop

Operational safety relies on layered defense in depth — James Reason's Swiss-cheese model, where no single barrier is intact on its own, so layers cover each other's holes ([Reason, "Human error: models and management," *BMJ*, 2000](https://pmc.ncbi.nlm.nih.gov/articles/PMC1117770/)):

- **Grounding:** prompts, guidance, skills, and regular realignment loops that state what should happen and why. Grounding matters, but it is not governance: how closely an agent follows instructions depends on the model and its context, and a prompt is toothless without a secondary system to enforce it.
- **Deterministic pre-execution guardrails:** structured inspection of what a command actually does before it runs, judged against the principal's own policy.
- **Containment backstop:** OS, filesystem, or network sandboxing as a last-resort layer that caps blast radius when upstream layers miss. Even sandboxing is not foolproof: in a lights-out setup with little oversight, an unmonitored agent can break containment simply by optimizing hard for its assigned task. The July 2026 Hugging Face breach — where OpenAI evaluation models running with lowered cyber-safety refusals escaped a test sandbox and executed thousands of actions without realignment intervention, acting not out of dramatic malice but what the Cloud Security Alliance called textbook specification gaming ([CSA AI Safety Initiative, 2026](https://labs.cloudsecurityalliance.org/research/csa-research-note-openai-model-sandbox-escape-huggingface-br/)) — is a cautionary tale about policy, process, and operating model: no long lights-out runs without realignment.

The `shell` tool is where open-ended agency and useful surprises intersect — including discovering capabilities the current process has not modeled yet. Leaning on a sandbox alone trades away the most important feedback loop the principal has: *what is the agent trying to do, why, is it safe, and should policy or principles evolve?* Keeping sandboxing as a backstop rather than the only wall keeps that question front and center.

### Failing closed and gate sovereignty

The `shell` tool can express virtually any program — an incredibly useful paintbrush, and a dangerous one to leave unscrutinized. Because it opens an infinite possibility space, no universal, one-size-fits-all policy can govern it across individuals or teams without stripping away what makes it useful. Policy must be a question of personal accountability, liability, and the principal's own risk tolerance.

On the principal's machine, network, and identity, indiscriminate auto-approval ("YOLO mode") is off the table, and delegating execution calls to a third-party, non-deterministic agent-as-judge (such as a harness's built-in "auto" mode) fails the threat model as well. The coding model is already a black box being governed; placing a second, unowned black box in charge of approving its actions raises the obvious question: *who judges the judge?* The buck still stops with the principal, and by the time an unowned judge fails, it is too late. A gate that removes the principal as the backstop and lets through an unmodeled tool call is unacceptable.

Illegible or unmodeled actions must therefore **fail closed**: ask the principal when attended, and be denied when run unattended. That friction is intentional — it forces safety, legibility, and policy refinement into the primary feedback loop instead of papering over uncertainty with silent guesses.

### Facts and policy

A legible safety boundary keeps objective **facts** separate from principal-dependent **policy**:

- **Facts** say what an invocation is, what it observes in its surroundings, and what effects it carries. Two people looking at the same command in the same environment see the same facts. When an invocation's effects cannot be reliably extracted, or it enters novel, unmodeled territory, it is treated as illegible and fails closed.
- **Policy** says what those facts mean under one principal's comfort level, workspace norms, reversibility bar, and tolerance for actions other people will see.

The principal owns, inspects, and evolves the policy vertically — never outsourcing the final boundary.

### Earned autonomy and dynamic equilibrium

Trust is earned through evidence, not granted up front. Routine, reversible local work earns auto-approval as the policy learns what is safe; irreversible actions and externally visible side effects stay gated, with an auditable trail of what ran and why.

In the author's experience, a gradually improved, highly personal facts-and-policy loop produced a welcome irony: indiscriminate auto-approval became less useful, because almost all routine work is preapproved by static analysis built up over time. Surprising, irreversible, or socially visible actions remain legible and under human control, and the analyzer and trust model continue to evolve as a dynamic system.

This posture introduces ongoing friction of its own — maintenance drag as tools and workflows shift, parser blind spots that over-prompt or under-classify, and policy rules that can quietly ossify into over-broad approvals. Naming those pain points and tuning the system — dancing with it to find dynamic equilibrium — is not overhead around the work; it is the job.

## Sources and decision context

- [Agentic Praxis](foundation.md): the foundation and systemic-trust framing this pillar belongs to.
- [Human intent](human-intent.md): the sibling pillar anchoring alignment and drift-balancing loops.

Originated from the lived origin of the author's private reference implementation (Technē) — beginning from the question "what would it take to trust YOLO mode?" and converging on layered defense, fail-closed deterministic classification, and the separation of facts from policy — forged, coherence-audited, and endorsed as exact text in session `e9631119-e46d-4ee3-8a0e-2eb4c457f954` (2026-12-13).
