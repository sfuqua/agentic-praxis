---
kind: governance-record
status: ratified
last_reviewed: 2026-12-16
last_updated: 2026-12-17T04:55:24Z
last_updated_by_session: ec160fc2-f635-4e10-a97a-51ae8931aecb
description: >-
  Necessary interlocking capabilities for a healthy agentic environment —
  balancing against inevitable drift, grounding maintaining agents, and leaving
  personal workflow choices in negative space.
---

# System Capabilities

## Governing text

### Why these systems exist

Adopting the framework described in this repository does not mean installing a
fixed bundle of hooks or ceding execution policy to an external package.
Enforcement belongs to the environment that adopts these principles — whether
that takes the form of a local governance backend, repository hooks, branch
protection and code-owner rules, or opt-in practice plugins.

The starting premise is simple: **drift and misalignment are inevitable on a
long enough time horizon** — whether that horizon is hours or months. In an
agentic environment, fast output amplifies that drift unless balancing loops
are built into the system itself. The goal is high-throughput engineering that
stays sustainable because feedback loops catch drift before it compounds.

What follows is a set of necessary (though likely not sufficient) interlocking
capabilities for a healthy agentic environment. Each can be built in a hundred
different ways. Taken together, they serve two audiences: humans designing or
tuning an environment, and agents maintaining those systems and their
subsystems who need grounding to protect against *systemic* drift over time.

### 1. Intent maintenance and governance

Anchored in [Human Intent](human-intent.md) and [Problem Shapes](problem-shapes.md).

- **A canonical, searchable intent repository:** a known home where human
  intent is clearly delineated from ordinary prose, plans, and specifications
  (for example, a dedicated governance folder or localized `INTENT.md` tree),
  with root repository instructions pointing agents to how to find it.
- **Protection for governing intent:** a mechanism (such as harness hooks,
  static classification, or repository review gates) that prevents unendorsed
  edits from silently propagating into shared truth.
- **Accountable-owner (DRI) resolution:** directly responsible individuals
  baked into the system and process — both recording who endorsed an intent
  record and resolving who must answer when a proposed change or named break
  touches it.
- **Adversarial review against intent:** a subsystem, recurring process, or
  ritual that uses governing intent during planning and implementation review
  to surface drift, mirage requirements, and unnamed breaks before work lands,
  and tend towards recovery from drift over time.

### 2. Upstream decision-quality accountability ("shift left")

*Detailed philosophical record forthcoming
([sfuqua/agentic-praxis#6](https://github.com/sfuqua/agentic-praxis/issues/6)).*

Heavy use of agents makes building the wrong thing, or shipping a half-baked
thought, easy, fast, and cheap (at first). An adopting environment needs
systems that push accountability for idea and decision quality *upstream* onto
the operator before work enters implementation (for example, adversarial
idea-forging loops, dedicated skills or subagents for pressure testing, and ROI
and mission-alignment checks on proposed changes, especially for new systems or
feedback loops). This complements downstream intent review by challenging
whether an idea should become intent or work in the first place.

### 3. Operational friction, local observability, and kaizen

*Detailed philosophical record forthcoming
([sfuqua/agentic-praxis#7](https://github.com/sfuqua/agentic-praxis/issues/7));
touches the friction flywheel in [Operational Safety](operational-safety.md).*

Workflows and tools are deeply personal. Shared systems have real value, but an
environment that does not empower and encourage individuals to fix their own
friction creates a systemic risk of feedback that shifts into repeated
complaining, and learned powerlessness. An adopting environment closes the
loop across four linked capabilities:

- **Operational friction capture:** a lightweight feedback loop for recording
  and prioritizing interruptions to flow (recurring prompts, misaligned
  instructions, avoidable rework).
- **Local, per-user observability:** operator-owned visibility that exposes, on
  demand, the same signals and metrics used to identify friction —
  self-instrumentation for the practitioner rather than top-down surveillance;
  aggregate measures can be useful for a team, but each operator *must* be able
  to reality check their own experience and identify where *they* are stumbling.
- **Low-cost point kaizen:** fast, localized improvements made right where an
  individual feels friction (tweaking an instruction, refining a permission
  rule, pruning stale context) — systems and habits that make fixing small
  friction cheaper than working around it, keeping the environment lean rather
  than letting it rot over time.
- **System kaizen feedback loop:** periodic, cross-cutting improvement that
  steps back from individual tweaks to examine patterns across accumulated
  friction signals and redesign the underlying workflow, architecture, or
  feedback loop itself.

### 4. Operational safety and permissions

Anchored in [Operational Safety](operational-safety.md).

An adopting environment needs a system for facilitating — or an explicit,
defended point of view on — both:

- **Safe `pwsh`/`bash` execution outside sandboxes:** how open-ended shell
  invocations are inspected, gated, or contained when running under the
  principal's identity.
- **General file, network, and tool permissions:** how non-shell capabilities
  are bounded across local workspaces, external systems, and socially visible
  actions.

The requirement is not a blanket ban on any specific command. It is that the
environment names what is possible, picks a lane, and puts an accountable
principal's name on the risk — even when the chosen stance is *"I accept this
risk and accountability for how it impacts my team."*

### Negative space

This doctrine deliberately does **not** prescribe how an individual developer
builds software or decides what they are comfortable putting their name on:

- **Personal engineering workflow:** code review comfort levels, design
  ceremony, planning processes, and review cadence remain the practitioner's
  call.
- **Deterministic verification gates:** builds, linters, formatters, and test
  suites are implied as part of kaizen and keeping a system healthy, but
  specific quality bars are local taste — if you care about a dimension,
  enforce it statically; if you choose not to, you own the entropy trade-off.
- **Workspace isolation and parallelization:** git worktrees, dynamic
  allocation, or fixed slot pools (which can help guard against over-multitasking)
  are personal craft choices, not doctrine mandates.
- **Enforcement mechanics:** how each capability above is implemented stays
  with the adopting environment.

## Sources and decision context

### References

- [Agentic Praxis](foundation.md): sustainable engineering, negative space, and Systemic Trust.
- [Human Intent](human-intent.md) and [Operational Safety](operational-safety.md): the existing philosophical pillars anchoring capabilities 1 and 4.
- [Problem Shapes](problem-shapes.md): practitioner tools addressing recurring failure modes.
- Donella H. Meadows, *Thinking in Systems: A Primer* (Chelsea Green Publishing, 2008) — balancing loops, dancing with systems, and common failure modes or traps of systems.

### Amendments

- **Origin (2026-12-14):** Drafted from an elenctic design dialogue, sculpted with author redlines, and endorsed as exact text establishing the four system capabilities and negative space. Session `e87a008e-76ce-44b6-a85b-9f845ed0823f`.
- **Anti-drift reframe and references (2026-12-16):** De-Proper-Nouned "Agentic Praxis", replaced the opening with *Why these systems exist* (centering inevitable drift and the dual human/agent audience), and structured `Sources and decision context` (`sfuqua/agentic-praxis#9`). Session `ec160fc2-f635-4e10-a97a-51ae8931aecb`.
