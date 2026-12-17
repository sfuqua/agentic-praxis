---
kind: governance-record
status: ratified
last_reviewed: 2026-12-16
last_updated: 2026-12-17T04:55:24Z
last_updated_by_session: ec160fc2-f635-4e10-a97a-51ae8931aecb
description: >-
  The doctrine's first principle: human intent as a first-class primitive in an
  agentic project — what intent is, how it changes, and who answers for a
  change.
---

# Human Intent

## Governing text

### What intent is

The doctrine's first principle is that a well-maintained agentic project treats human intent as a first-class primitive. *Intent* in this context is a written description of the desired goals and outcomes of a system (such as a product, a harness, a factory, or a team), as framed by the accountable principal — generally a person or team. (This defines durable *system intent*; ephemeral *delegation intent* is distinguished in [System intent vs. delegation intent](#system-intent-vs-delegation-intent).)

Intent is distinct from a plan or specification — though conceptually there is overlap and no firm dividing line — in its durability and specificity. It should be both *durable* and *resilient* to day-to-day changes in the specific behaviors of the system it governs, except when describing invariants of those behaviors *is* the goal. That requires intent to be detailed enough to judge whether a system is serving its purpose (and whether proposed changes are aligned), while staying abstract enough so as to:

- Not describe the *current specifics* of the system in a way that requires revising every time the system changes.
- Not *prescribe* a specific roadmap, leaving slack and room for equifinality in how the system evolves or self-organizes to serve the intent.

Intent states timelessly what should be true: something not yet true is pending work, something false is a defect, and either is open to discussion. It describes systems, subsystems, and their interactions, including the need for a feedback loop, but not the specific actors or the loop's requirements except by example. In Meadows's terms (*Thinking in Systems*, 2008), it works primarily at the level of goals, structure, and system-wide rules (leaving operational rules and parameters to plans and code), and we protect slack in the system by intentionally avoiding getting overly specific or prescriptive.

Sometimes that flexibility cannot hold, and intent asserts an invariant, with its reason. Invariants are the exception that makes the rule: they anchor the intent and give it structure, so the rest can flex while staying tethered. Because each one spends slack, we should be judicious with introducing them, and they should draw directly from the values and mission of the system or product they govern (in effect, grounded in the paradigm, as Meadows defines it), stating both *why* the invariant holds and what (if anything) would warrant revisiting it.

Intent is loosely coupled to the system it governs. Codifying anything is lossy and immediately out of date: as James C. Scott puts it in *Seeing Like a State* (1998), a cadastral map — a state's simplified tax map of land — is "very much like a still photograph of the current in a river," and Peter Naur argues that a program's theory cannot be fully written down ("Programming as Theory Building," 1985). Loose coupling protects the metis and the slack, and lets intent live outside the system's repository, provided drift is accounted for. Every well-maintained project therefore needs a known intent corpus; it may span several sources rather than one folder, and the first step is to identify what already exists before building anything new.

#### Common anti-patterns (non-normative)

These are illustrative failure modes, not an exhaustive checklist:

- **Dates, except for grounding:** timelines and target dates belong to plans, not durable intent.
- **Pinning implementation specifics:** citing concrete file paths, type names, or enum values outside clearly marked examples couples intent to the current codebase rather than the goals it serves. Guarding against breaking changes matters, but belongs in contracts and tests rather than repeated inside every intent record. A close cousin is treating examples as exhaustive or writing black-and-white taxonomies — `"X, not Y"` phrasing where an illustration quietly gets re-read as a durable constraint.
- **Unqualified rigid normative language:** words like `"must"`, `"will be"`, and `"cannot"` introduce rigidity into a system meant to stay resilient. Reserve them for true invariants, and qualify each one with why it holds and what would warrant revisiting it.

### Changing intent

Drift between intent and practice is a given — Argyris and Schön's gap between espoused theory and theory-in-use — and the system accounts for it in its feedback loops rather than assuming it away. An intent subsystem introduces two risks of its own: the body of intent can become internally incoherent or self-contradictory, and — because codification is inherently lossy and begins aging immediately — it can silently diverge from the system it governs. Slack in its constraints and periodic coherence checks (surfacing drift and recommending remediation) mitigate both. Every change to intent is therefore an event that triggers a coherence check: intent may change often, but each change is high-scrutiny and is not complete until its consequences have been carried back into the system.

A change to written intent can come before or after the system it governs:

1. When intent changes first, the system needs to adjust, which should be tracked as pending work that captures the known drift and keeps it visible.
2. When the governed system changes first, intent is catching up, and the change process should discern which observations about the system are being codified retroactively as intent, and what remains deliberately undescribed.

An agent-proposed change to intent receives particular scrutiny — not only because the governed system is proposing its own constraints and rewriting intent to match practice is the easiest way to launder drift, but also because fluent proposals make it tempting to skip the productive friction of human judgment. Hand-writing intent is high cost and not always worth it, so agent drafting has a place; yet entropy and rot inside governing intent are the most expensive places in the system for them to accumulate, because downstream work amplifies whatever sits there. Intent can also be clarified independently of any system change; the coherence check then revisits work that depended on the reading the clarification rules out.

### Accountability for intent changes

Every change to intent carries an accountable principal (for now, a human), provenance, rationale, its weight and what would warrant revisiting it, and its negative space: the room available for future judgment. All changes, but especially clarifications, risk consuming *slack* in the system; the amendment gate and coherence checks double as opportunities to spot check that intent remains *intent* as opposed to a formal specification (see [What intent is](#what-intent-is)).

Ultimately the accountable principal *owns* the impact of an intent change; it's not possible to *enforce* a distinction between careful or careless approval. The system establishes a checkpoint, enough metadata for auditability and revisiting, and facilitates entering a change record into a ledger kept in good faith: a mistake can be caught before it reaches shared truth (such as a Git upstream), and it may be formally amended after, but once incorporated it is owned by the approver. This is an accountability practice, not a compliance control.

The pull to approve without careful reading is natural too, so review is designed to be sustainable: increments small enough to read, ceremony whose reviewed content stays sparse, and formality that leaves room for looser guardrails as intent zooms from system-level durable records to working plans, with friction being kept on paths where accountability is non-negotiable. Keeping intent beside the system it governs makes every change an opportunity to keep them synchronized, in both directions. Intent kept deliberately apart — another repo, a separate platform — demands a recurring sideband audit as its balancing loop; such a loop is still useful with colocated intent, but serves as maintenance instead of being critical path.

### Recording intent

Governing intent is kept visibly separate from its provenance, its rationale, agent inference, and the means chosen to carry it out, so a reader can always tell what binds from what explains. Not every approval is an endorsement of intent: capture is warranted when consequential synthesis — a breakthrough, a reconciliation, a hard-won clarification — would otherwise be lost, and where existing intent and delegated discretion already settle a question, no ceremony is needed.

Each agreement has one canonical home, preferably the project's or team's established source of truth; a second governing copy is a future contradiction. One person's endorsement governs agents acting for that person but does not imply a team's adoption. What is approved is exactly what is applied: a change is reviewed as its exact record and diff, and if the baseline moves underneath it, it is reviewed again.

### Intent and plans

Work moves from idea to intent to plan to implementation, and the implementation is the ultimate de facto specification. Each step colors in detail the previous one left open, by necessity, since no intent is complete. Plans may contain intent but are not intent: they are someone's working answer to it, drawn in pencil. As reimplementation becomes cheaper, what ultimately matters is the intent — so plans are treated as inherently disposable, because *they are not intent*. That does not mean a plan cannot be high-value or semi-durable, but if part of it is intended to govern over time, that part should be extracted and reframed as intent. The gap between intent and plan is the slack that enables an autonomous agent (and its delegates) to identify gaps or defects, improvise solutions within its authority, and judge success without overfitting to a rigid checklist. This ultimately enables *satisficing* — choosing a solution that satisfies established bounds without hyper-optimizing — within a system of bounded rationality. Intent serves as both the floor — the minimum bar for acceptance — and the trellis or scaffold for unforeseen improvements to emerge in a plan. The intent *enables* reworking the plan, or is revised by issues raised while working through it. A requirement in a plan or spec is debatable within the intent it serves; approval of a requirement carries an implicit "as long as it serves canonical intent" if no other qualification is provided.

Principal intent is always designated as such and, where feasible, qualified by its reasons and by the weight of the endorsement behind it. Governing records receive the most ceremony, but a snippet ratified for one unit of work can anchor a plan or issue from inside the fence. In a UX spec, we might include the principal's verbatim: "I like purple here, more than blue, but what I really care about is a cooler palette; let's see mockups." That makes the agent-authored requirement "The button should be purple" both coherent and *revisable* under pressure. Only the principal's endorsement raises weight; anything not designated belongs to the plan, however carefully it was presented, and an agent may record that an artifact was presented to the principal, never that it was read, unless that endorsement is provided — and a record of endorsement must be *verifiable*.

### System intent vs. delegation intent

Principal intent comes in two kinds. This document primarily describes *system intent*: what should be true of the system — "X should be so." Delegation intent says what the principal expects of a delegate for one unit of work — "in this session, I want to accomplish Y" — much as a commander's intent frames one operation for subordinates who will meet circumstances the order did not foresee (U.S. Army, ADP 6-0, *Mission Command*, 2019). It is explicitly designated as principal intent, inherently ephemeral, and binds only the work it was given for; it is not a plan, and it does not become system intent unless the principal indicates it should be treated as durable. Delegation intent is grounded in system intent rather than a substitute for it.

## Sources and decision context

### References

- [Agentic Praxis](foundation.md): the foundation this principle belongs to.
- Donella H. Meadows, *Thinking in Systems: A Primer* (Chelsea Green Publishing, 2008) — leverage points (paradigm, goals, system rules, structure vs. parameters), balancing loops, dancing with systems, and common failure modes or traps of systems.
- James C. Scott, *Seeing Like a State: How Certain Schemes to Improve the Human Condition Have Failed* (Yale University Press, 1998) — cadastral maps, *metis*, and how overly rigid codified schemes can fall short of their goals when they override local practical knowledge.
- Peter Naur, "Programming as Theory Building," *Microprocessing and Microprogramming* 15(5), 1985 — why a program's theory cannot be fully written down in code or documentation.
- Chris Argyris & Donald A. Schön (influence) — the recurring distinction across Argyris's organizational-learning work between *espoused theory* and *theory-in-use*.
- U.S. Army, *ADP 6-0: Mission Command: Command and Control of Army Forces* (2019) — commander's intent as precedent for ephemeral delegation intent.

### Amendments

- **Origin and initial sections (2026-12-08):** Moved verbatim from the doctrine README into its own record before first merge, establishing *What intent is*, *Changing intent*, *Accountability for intent changes*, *Recording intent*, and *Intent and plans* as exact endorsed text. Session `389af9a9-3842-4595-afe8-046b3ba9a521`.
- **System intent vs. delegation intent (2026-12-09):** Distinguished durable *system intent* from ephemeral *delegation intent* to resolve the coherence gap exposed by per-session verbatim intent bindings. Session `389af9a9-3842-4595-afe8-046b3ba9a521`.
- **Definition, anti-patterns, phrasings, and references (2026-12-16):** Opened *What intent is* with a concrete definition and non-normative anti-patterns, refined Meadows rules, invariants, agent-change scrutiny, plan disposability/satisficing, and delegation-intent phrasing, dropped unread inline citations, and structured `Sources and decision context` (`sfuqua/agentic-praxis#9`). Session `ec160fc2-f635-4e10-a97a-51ae8931aecb`.
