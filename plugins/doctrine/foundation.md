---
kind: governance-record
status: ratified
last_reviewed: 2026-12-16
last_updated: 2026-12-17T04:55:24Z
last_updated_by_session: ec160fc2-f635-4e10-a97a-51ae8931aecb
description: >-
  Cross-project agentic engineering doctrine distilled from lived practice:
  sustainable engineering, protected negative space, and human intent as a
  first-class primitive.
---

# Agentic Praxis

## Governing text

Agentic Praxis is a cross-project engineering doctrine: the practices its author brings to any agentic software project, distilled from lived experience into prose. It is *techne*, craft knowledge in the ancient Greek sense, distilled from *metis*, the practical, experience-bound knowledge that James C. Scott sets against it (*Seeing Like a State*, 1998): the accumulated experiments, false starts, and settled habits that built the doctrine over time. It evolves with the author and represents AI-assisted development as he understands, models, and teaches it at any given time.

The doctrine serves sustainable engineering and holistic system design, as a counterweight to industry pressure that rewards output such as lines of code or pull-request counts. It protects negative space and slack in the systems it governs. By design, it is lossy: it draws a permeable fence, leaves room for judgment, and names that room where it can rather than attempting to specify everything.

Slack and negative space are part of the craft: judgment shows in what a system leaves out as much as in what it includes, and in the room it keeps for intent not yet known. Holding that ambiguity and designing it into a system remains, for now, a human act. In the author's experience across models from several labs, an LLM can entertain ambiguity and discuss it, but once it moves from discussion to action it compulsively fills the canvas, treating open questions as unfinished work and deliberate omission as gaps. The doctrine holds this as an axiom of lived experience, kept until practice shows otherwise, and designs around it rather than hoping it away.

*Related reading (outside the doctrine): the author goes deeper on this philosophy in ["The negative space of good code"](https://medium.com/@sanssariph/the-negative-space-of-good-code-20371b97f28e) — written the old-fashioned way (organic, artisanal, zero agentic prose), if that's appealing.*

In any collaborative or adopting environment, first understand the local environment and agree on the problem; then offer a tool from experience — "I've had success with this pattern for this problem; are you open to it, or is there another way?" — and stay open to a different solution.

### Systemic Trust

Accountability and trust are the balancing loops that weigh against output-only velocity. The aspiration is bounded, earned delegation: how much can a human safely and usefully hand off without micromanaging? That will never be everything — some judgments stay human — yet well-understood classes of work can run nearly hands-off once the right system actors and feedback loops are in place.

It helps to borrow the classic *principal–agent* frame here, because it is right on the nose: the **principal** is the human on whose behalf an agent acts, and the one who answers for what happens. Earning systemic trust across that boundary is an organizational-psychology problem translated into technical system design, resting on two co-equal pillars:

1. **[Human intent](human-intent.md)** — *is this useful to run unsupervised, and for how long before checking progress and alignment?* Written intent helps a principal plan, and an intentionally designed process that checks new work against ratified intent acts as the balancing loop against drift.
2. **[Operational safety](operational-safety.md)** — *is this safe to run unsupervised under the principal's identity, machine, and network?* Even a well-aligned agent behind an opaque or unowned execution boundary is unsafe, if only due to the potential to *make mistakes*.

[Problem shapes](problem-shapes.md) catalogs recurring problems met in agentic projects and the tools reached for when meeting them.

## Sources and decision context

### References

- James C. Scott, *Seeing Like a State: How Certain Schemes to Improve the Human Condition Have Failed* (Yale University Press, 1998) — *metis*, legibility, and how overly rigid codified schemes can fall short of their goals when they override local practical knowledge.
- Donella H. Meadows, *Thinking in Systems: A Primer* (Chelsea Green Publishing, 2008) — balancing loops, dancing with systems, and common failure modes or traps of systems.
- Steven Fuqua, ["The negative space of good code"](https://medium.com/@sanssariph/the-negative-space-of-good-code-20371b97f28e) — companion essay on negative space and deliberate omission.

### Amendments

- **Origin (2026-12-08):** Distilled from an earlier private ethos record inside Technē (the author's private reference implementation) during a design discussion on specialist reviewers; reconciled to operator decisions and endorsed as exact text. Session `389af9a9-3842-4595-afe8-046b3ba9a521`. Deliberately unresolved here: any falsifier for the doctrine's claims.
- **Slack and negative space (2026-12-08):** Added the negative-space axiom paragraph explaining why LLMs fill deliberate omissions once moving from discussion to action, and relocated the human intent principle to [human-intent.md](human-intent.md) before first merge. Session `389af9a9-3842-4595-afe8-046b3ba9a521`.
- **Standalone custody and decoupling from Technē (2026-12-13):** Renamed the foundation to Agentic Praxis for public custody in `agentic-praxis`, removing Technē-relative framing and private links while preserving session provenance. Session `3b60567a-2e7b-43cf-949e-17a277282112`.
- **Systemic trust and operational safety (2026-12-13):** Replaced `Principles` with `Systemic Trust`, introducing the principal–agent frame and fanning out to [human intent](human-intent.md) and [operational safety](operational-safety.md). Session `e9631119-e46d-4ee3-8a0e-2eb4c457f954`.
- **Anchoring *techne* and *metis* (2026-12-13):** Anchored *metis* explicitly in Scott and *techne* in the ancient Greek craft sense, removing unanchored use from frontmatter. Session `b599a8d1-87e5-470f-9789-2df41a3603cd`.
- **Review cleanup and references (2026-12-16):** Refined author-evolution and canvas-filling phrasing, removed the `"offered, not imposed"` slogan, and structured `Sources and decision context` into references and concise amendments (`sfuqua/agentic-praxis#9`). Session `ec160fc2-f635-4e10-a97a-51ae8931aecb`.
