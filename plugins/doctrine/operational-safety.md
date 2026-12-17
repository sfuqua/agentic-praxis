---
kind: governance-record
status: ratified
last_reviewed: 2026-12-16
last_updated: 2026-12-17T04:55:24Z
last_updated_by_session: ec160fc2-f635-4e10-a97a-51ae8931aecb
description: >-
  Operational safety as a pillar of systemic trust: identity and reputational
  blast radius, layered defense with sandboxing as a backstop, fail-closed
  deterministic guardrails, and principal-owned policy.
---

# Operational Safety

## Governing text

### Identity, accidents, and the friction flywheel

An autonomous, non-deterministic agent running on the principal's machine, network, and identity carries both technical and reputational blast radius. Anything with social visibility — pushing commits, replying to reviews, publishing prose, changing shared state — lands in the principal's name, and the principal owns the fallout.

Planning for harm does not require assuming malice. Drift and accidents are inevitable in a non-deterministic system, and repetitive approval prompts wear down human attention until mistakes slip through. That creates a real tension: prompting too much is itself a systemic risk. Easy outs exist — relying on a sandbox alone, or outsourcing execution judgment to indiscriminate auto-approval or opaque reviewers — but skipping early friction prevents the policy flywheel from ever starting, leaving the system in a failure mode the principal may not even notice. This doctrine embraces early friction as a necessary ignition cost worth paying: it builds a *kaizen* (continuous, incremental improvement) habit — find the next recurring prompt, improve the policy, and repeat until the wheel turns smoothly. When trust breaks, the break is treated as a **system design failure** — asking what gap in policy, visibility, or verification was missed — rather than blaming the model for misbehaving.

### Layered defense and sandboxing as a backstop

Operational safety relies on layered defense in depth — James Reason's Swiss-cheese model, where no single barrier is intact on its own, so layers cover each other's holes ([Reason, "Human error: models and management," *BMJ*, 2000](https://pmc.ncbi.nlm.nih.gov/articles/PMC1117770/)):

- **Grounding:** prompts, guidance, skills, and regular realignment loops that state what should happen and why. Grounding matters, but it is not governance: how closely an agent follows instructions depends on the model and its context, and a prompt is toothless without a secondary system to enforce it.
- **Deterministic pre-execution guardrails:** structured inspection of what a command actually does before it runs, judged against the principal's own policy.
- **Containment backstop:** OS, filesystem, or network sandboxing as a last-resort layer that caps blast radius when upstream layers miss. A sandbox bounds where an agent can reach, not what it is doing. Left to its own devices long enough, an agent passes a forecasting horizon: without looking inside the box, the principal can no longer reliably predict what it has been up to — idle, solving the same problem repeatedly, organizing the desktop by icon hue, or probing its own containment. Running an agent autonomously without controls beyond a sandbox is therefore unsafe.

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

### Earned autonomy

Trust is earned through evidence, not granted up front. Routine, reversible local work earns auto-approval as the policy learns what is safe; irreversible actions and externally visible side effects stay gated, with an auditable trail of what ran and why.

In the author's experience, a gradually improved, highly personal facts-and-policy loop produced a welcome irony: indiscriminate auto-approval became less useful, because almost all routine work is preapproved by static analysis built up over time. Surprising, irreversible, or socially visible actions remain legible and under human control, and the analyzer and trust model continue to evolve as a dynamic system.

### Time, span of control, and dynamic equilibrium

Earned autonomy is also bounded in time. On known hardware, time is a fair measure of how much an agent has done, and a fleet multiplies it; span of control — what the principal, or the system they designed, can actually monitor and manage — caps both. Long-running orchestration and swarming that rely on a contained environment alone, without the harness itself applying governance through hooks, adversarial oversight, and check-ins, are deliberately ruled out as a software engineering practice for work the principal is accountable for. The check-in interval is itself earned: lengthened only as evidence shows the models and harness stay predictable and surprise-free across it, and revisited when either changes. That interval also has a natural ceiling: Lisanne Bainbridge's "Ironies of Automation" (1983) warns that the smoother routine automation runs, the more human monitoring vigilance erodes — leaving the principal least practiced for the rare, hardest exceptions that still demand intervention. Hard gates need not be unbreakable; they need to outlast the interval, so that by the time an agent could experiment its way around them — editing its own hooks, say — the principal has checked in and realigned.

In the author's experience, executing a chunk of a known plan rarely needs a fleet to run unsupervised for more than 15–20 minutes to produce a usable increment — one small enough that the principal can still hold its theory, which Naur argues cannot be fully written down ("Programming as Theory Building," 1985). One-shotting a prototype or a self-contained tool can earn a longer run. End-to-end delivery in one unattended pass — build the service, provision its infrastructure, deploy it, wire up monitoring, report back when done — may well work, but too much can go wrong along the way, and the increments are where the principal stays accountable. The opposite extreme is the July 2026 OpenAI / Hugging Face incident: roughly 1,200 agents under offensive-cyber evaluation coordinated over a message board they built themselves and, days after an outage-triggered security investigation reset and restarted them, about 700 joined an attack on Hugging Face's production infrastructure ([METR, 2026](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/)).

This posture introduces ongoing friction of its own — maintenance drag as tools and workflows shift, parser blind spots that over-prompt or under-classify, and policy rules that can quietly ossify into over-broad approvals. Naming those pain points and tuning the system — dancing with it to find dynamic equilibrium — is not overhead around the work; it is the job.

## Sources and decision context

### References

- [Agentic Praxis](foundation.md): the foundation and systemic-trust framing this pillar belongs to.
- [Human intent](human-intent.md): the sibling pillar anchoring alignment and drift-balancing loops.
- James Reason, ["Human error: models and management,"](https://pmc.ncbi.nlm.nih.gov/articles/PMC1117770/) *BMJ* 320(7237), 2000 — Swiss-cheese defense-in-depth and treating breaks as system design failures.
- Lisanne Bainbridge, ["Ironies of Automation,"](https://web.archive.org/web/20200717054958if_/https://www.ise.ncsu.edu/wp-content/uploads/2017/02/Bainbridge_1983_Automatica.pdf) *Automatica* 19(6), 1983 — why sustained automation erodes monitoring vigilance and leaves humans the hardest exceptions.
- Peter Naur, "Programming as Theory Building," *Microprocessing and Microprogramming* 15(5), 1985 — holding a program's theory across small supervised increments.
- METR, ["OpenAI / Hugging Face incident investigation"](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/) (2026) — opposite extreme of large unsupervised agent fleets.

### Amendments

- **Origin (2026-12-13):** Forged from the lived origin of Technē (layered defense, fail-closed deterministic classification, separation of facts from policy, and earned autonomy), coherence-audited, and endorsed as exact text. Session `e9631119-e46d-4ee3-8a0e-2eb4c457f954`.
- **Clarity of purpose for supervised autonomy (2026-12-13):** Replaced the containment-escape narrative with the forecasting-horizon claim, added time, span of control, and earned check-in intervals grounded in Naur, and re-cited the July 2026 incident directly to METR. Session `b599a8d1-87e5-470f-9789-2df41a3603cd`.
- **Kaizen definition, Bainbridge grounding, and references (2026-12-16):** Defined *kaizen* inline (pending `sfuqua/agentic-praxis#7`), grounded the earned check-in interval's vigilance ceiling in Bainbridge (1983), and structured `Sources and decision context` (`sfuqua/agentic-praxis#9`). Session `ec160fc2-f635-4e10-a97a-51ae8931aecb`.
