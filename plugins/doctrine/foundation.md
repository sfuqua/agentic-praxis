---
kind: governance-record
status: ratified
last_reviewed: 2026-12-13
last_updated: 2026-12-14T04:25:54Z
last_updated_by_session: b599a8d1-87e5-470f-9789-2df41a3603cd
description: >-
  Cross-project agentic engineering doctrine distilled from lived practice:
  sustainable engineering, protected negative space, and human intent as a
  first-class primitive.
---

# Agentic Praxis

## Governing text

Agentic Praxis is a cross-project engineering doctrine: the practices its author brings to any agentic software project, distilled from lived experience into prose. It is *techne*, craft knowledge in the ancient Greek sense, distilled from *metis*, the practical, experience-bound knowledge that James C. Scott sets against it (*Seeing Like a State*, 1998): the accumulated experiments, false starts, and settled habits that show the doctrine was earned. It represents AI-assisted development as the author understands, models, and teaches it, not a claim to be an exemplar or the best way. The doctrine evolves with their growth and should be revisited when it no longer reflects how they work.

The doctrine serves sustainable engineering and holistic system design, as a counterweight to industry pressure that rewards output such as lines of code or pull-request counts. It protects negative space and slack in the systems it governs. By design, it is lossy: it draws a permeable fence, leaves room for judgment, and names that room where it can rather than attempting to specify everything.

Slack and negative space are part of the craft: judgment shows in what a system leaves out as much as in what it includes, and in the room it keeps for intent not yet known. Holding that ambiguity and designing it into a system remains, for now, a human act. In the author's experience across models from several labs, an LLM can entertain ambiguity and discuss it, but once it moves from discussion to action the canvas must be completely filled: an open question reads as unfinished work, and a deliberate omission reads as a gap. The doctrine holds this as an axiom of lived experience, kept until practice shows otherwise, and designs around it rather than hoping it away.

*Related reading (outside the doctrine): the author goes deeper on this philosophy in ["The negative space of good code"](https://medium.com/@sanssariph/the-negative-space-of-good-code-20371b97f28e) — written the old-fashioned way (organic, artisanal, zero agentic prose), if that's appealing.*

In any collaborative or adopting environment, the doctrine is offered, not imposed. First understand the local environment and agree on the problem; then offer a tool from experience — "I've had success with this pattern for this problem; are you open to it, or is there another way?" — and stay open to a different solution.

### Systemic Trust

Accountability and trust are the balancing loops that weigh against output-only velocity. The aspiration is bounded, earned delegation: how much can a human safely and usefully hand off without micromanaging? That will never be everything — some judgments stay human — yet well-understood classes of work can run nearly hands-off once the right system actors and feedback loops are in place.

It helps to borrow the classic *principal–agent* frame here, because it is right on the nose: the **principal** is the human on whose behalf an agent acts, and the one who answers for what happens. Earning systemic trust across that boundary is an organizational-psychology problem translated into technical system design, resting on two co-equal pillars:

1. **[Human intent](human-intent.md)** — *is this useful to run unsupervised, and for how long before checking progress and alignment?* Written intent helps a principal plan, and an intentionally designed process that checks new work against ratified intent acts as the balancing loop against drift.
2. **[Operational safety](operational-safety.md)** — *is this safe to run unsupervised under the principal's identity, machine, and network?* Even a well-aligned agent behind an opaque or unowned execution boundary is unsafe, if only due to the potential to *make mistakes*.

[Problem shapes](problem-shapes.md) catalogs recurring problems met in agentic projects and the tools reached for when meeting them.

## Sources and decision context

Distilled from an earlier private ethos record whose original split assumed
meta-engineering stayed inside one personal workshop; this doctrine is the
meta-engineering layer meant to travel. It originated inside Technē — the
author's private agentic development environment, which serves as its first
reference implementation — in session `389af9a9-3842-4595-afe8-046b3ba9a521` (human turns
H0–H14, 2026-12-08T18:16Z–19:13Z), a design discussion about specialist
reviewers that defend a subsystem's intent. Synthesized through blind
transcript review without parent-supplied interpretation; reconciled to
operator decisions and endorsed as exact text in the same session.

Deliberately unresolved here and not to be inferred: any falsifier for the
doctrine's claims.

The human intent principle and its change records moved to
[human-intent.md](human-intent.md) before the doctrine's first merge.

### Amendment: slack and negative space (2026-12-08)

The foundation asserted that the doctrine protects negative space without saying why. The operator stated it as an axiom of lived experience across models from several labs, first argued in the essay cited above: LLMs can discuss ambiguity but fill it once they act. This session gave a fresh instance: an agent read the README's "deliberately unresolved" marker as pending work and proposed resolving, then deleting, it. The amendment adds one paragraph after the foundation's second; all existing text is unchanged. Rejecting it leaves "protects negative space" asserted but unjustified.

### Amendment: standalone custody and decoupling from Technē (2026-12-13)

Rehoming the doctrine to its own public repository (`agentic-praxis`) exposed an inverted dependency on Technē in the foundation's framing and provenance links. The amendment renames the foundation to Agentic Praxis, removes repository-relative assumptions ("this repository" as Technē, future relocation), and replaces private internal links with plain-text origin provenance while preserving session IDs. Session `3b60567a-2e7b-43cf-949e-17a277282112`.

### Amendment: systemic trust and operational safety (2026-12-13)

Replaces the `Principles` heading with `Systemic Trust` — introducing the principal–agent frame and fanning out to two co-equal pillars: [human intent](human-intent.md) (usefulness and drift-balancing loops) and [operational safety](operational-safety.md) (safe execution under the principal's identity, layered defense with sandboxing as backstop, fail-closed deterministic guardrails, and principal-owned policy). Session `e9631119-e46d-4ee3-8a0e-2eb4c457f954`.

### Amendment: anchoring techne and metis (2026-12-13)

On re-reading, the operator found that the foundation and its frontmatter introduced *techne* and *metis* unanchored, which read as pretentious. They are a useful touchstone, not vocabulary the operator adopts outside of project codenames: *metis* is anchored deliberately in Scott, its only real prior art, and *techne* in the ancient Greek sense, as a touchstone rather than a citation. The amendment rewrites the sentence that introduces both terms and removes them from the frontmatter description; all other text is unchanged. Source: operator turns in session `b599a8d1-87e5-470f-9789-2df41a3603cd`. Endorsed as an exact change record and diff in the same session.
