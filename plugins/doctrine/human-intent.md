---
kind: governance-record
status: ratified
last_reviewed: 2026-12-08
last_updated: 2026-12-13T09:47:45Z
last_updated_by_session: 3b60567a-2e7b-43cf-949e-17a277282112
description: >-
  The doctrine's first principle: human intent as a first-class primitive in an
  agentic project — what intent is, how it changes, and who answers for a
  change.
---

# Human Intent

## Governing text

### What intent is

The doctrine's first principle is that a well-maintained agentic project treats human intent as a first-class primitive. Every such project needs a known intent corpus. The corpus may span several sources rather than one folder, and the first step is to identify what already exists before building anything new.

Intent is a container, not a skeleton. It states timelessly what should be true: something not yet true is pending work, something false is a defect, and either is open to discussion. It describes systems, subsystems, and their interactions, including the need for a feedback loop, but not the specific actors or the loop's requirements except by example. In Meadows's terms (*Thinking in Systems*, 2008), it works at the level of goals, rules, and structure rather than parameters. No firm line or fixed zoom level separates intent from a specification; the difference is specificity, and intent that stays unspecific protects slack.

Sometimes that flexibility cannot hold, and intent asserts an invariant, with its reason. Invariants are the exception that makes the rule: they anchor the intent and give it structure, so the rest can flex while staying tethered. Because each one spends slack, invariants should be few, should draw directly from the values and mission of the system or product they govern (in effect, grounded in the paradigm, as Meadows defines it), and should be revisited when that paradigm changes.

Intent is loosely coupled to the system it governs. Codifying anything is lossy and immediately out of date: a cadastral map is "very much like a still photograph of the current in a river" (Scott, *Seeing Like a State*, 1998), and a program's theory cannot be fully written down (Naur, "Programming as Theory Building," 1985). Loose coupling protects the metis and the slack, and lets intent live outside the system's repository, provided drift is accounted for.

### Changing intent

Drift between intent and practice is a given — Argyris and Schön's gap between espoused theory and theory-in-use (*Theory in Practice*, 1974) — and the system accounts for it in its feedback loops rather than assuming it away. An intent subsystem introduces two risks of its own. The body of intent can become incoherent or self-contradictory, which slack in its constraints and coherence checks over time, identifying drift and recommending remediation, mitigate. And every codification is lossy and stale the moment it is written. Every change to intent is therefore an event that triggers a coherence check: intent may change often, but each change is high-scrutiny and is not complete until its consequences have been carried back into the system.

A change to written intent can come before or after the system it governs:

1. When intent changes first, the system must adjust, which should be tracked as pending work that captures the known drift and keeps it visible.
2. When the governed system changes first, intent is catching up, and the change process should discern which observations about the system are being codified retroactively as intent, and what remains deliberately undescribed.

An agent-proposed change to intent receives particular scrutiny, because it is the governed system proposing its own constraints, and rewriting intent to match the system is the easiest way to launder drift. Intent can also be clarified independently of any system change; the coherence check then revisits work that depended on the reading the clarification rules out.

### Accountability for intent changes

Every change to intent carries an accountable principal (for now, a human), provenance, rationale, its weight and what would warrant revisiting it, and its negative space: the room available for future judgment. All changes, but especially clarifications, risk consuming *slack* in the system; the amendment gate and coherence checks double as opportunities to spot check that intent remains *intent* as opposed to a formal specification (see [What intent is](#what-intent-is)).

Ultimately the accountable principal *owns* the impact of an intent change; it's not possible to *enforce* a distinction between careful or careless approval. The system establishes a checkpoint, enough metadata for auditability and revisiting, and facilitates entering a change record into a ledger kept in good faith: a mistake can be caught before it reaches shared truth (such as a Git upstream), and it may be formally amended after, but once incorporated it is owned by the approver. This is an accountability practice, not a compliance control.

The pull to approve without careful reading is natural too, so review is designed to be sustainable: increments small enough to read, ceremony whose reviewed content stays sparse, and formality that leaves room for looser guardrails as intent zooms from system-level durable records to working plans, with friction being kept on paths where accountability is non-negotiable. Keeping intent beside the system it governs makes every change an opportunity to keep them synchronized, in both directions. Intent kept deliberately apart — another repo, a separate platform — demands a recurring sideband audit as its balancing loop; such a loop is still useful with colocated intent, but serves as maintenance instead of being critical path.

### Recording intent

Governing intent is kept visibly separate from its provenance, its rationale, agent inference, and the means chosen to carry it out, so a reader can always tell what binds from what explains. Not every approval is an endorsement of intent: capture is warranted when consequential synthesis — a breakthrough, a reconciliation, a hard-won clarification — would otherwise be lost, and where existing intent and delegated discretion already settle a question, no ceremony is needed.

Each agreement has one canonical home, preferably the project's or team's established source of truth; a second governing copy is a future contradiction. One person's endorsement governs agents acting for that person but does not imply a team's adoption. What is approved is exactly what is applied: a change is reviewed as its exact record and diff, and if the baseline moves underneath it, it is reviewed again.

### Intent and plans

Work moves from idea to intent to plan to implementation, and the implementation is the ultimate de facto specification. Each step colors in detail the previous one left open, by necessity, since no intent is complete. Plans may contain intent but are not intent: they are someone's working answer to it, drawn in pencil, because coloring it in differently is cheap. The gap between intent and plan is the slack that enables satisficing within bounded rationality (Simon, "A Behavioral Model of Rational Choice," 1955), with intent serving as both floor and trellis. The intent *enables* the recoloring, or is revised by issues raised in the course of coloring. A requirement in a plan or spec is debatable within the intent it serves; approval of a requirement carries an implicit "as long as it serves canonical intent" if no other qualification is provided.

Principal intent is always designated as such and, where feasible, qualified by its reasons and by the weight of the endorsement behind it. Governing records receive the most ceremony, but a snippet ratified for one unit of work can anchor a plan or issue from inside the fence. In a UX spec, we might include the principal's verbatim: "I like purple here, more than blue, but what I really care about is a cooler palette; let's see mockups." That makes the agent-authored requirement "The button should be purple" both coherent and *revisable* under pressure. Only the principal's endorsement raises weight; anything not designated belongs to the plan, however carefully it was presented, and an agent may record that an artifact was presented to the principal, never that it was read, unless that endorsement is provided — and a record of endorsement must be *verifiable*.

### System intent vs. delegation intent

Principal intent comes in two kinds. This document primarily describes *system intent*: what should be true of the system — "X should be so." Delegation intent says what the principal expects of a delegate for one unit of work — "in this session, I want to accomplish Y" — much as a commander's intent frames one operation for subordinates who will meet circumstances the order did not foresee (U.S. Army, ADP 6-0, *Mission Command*, 2019). It is designated, it binds the work it was given for, and it expires with that work; it is not a plan, and it does not become system intent unless the principal captures it as such. Delegation intent is grounded in system intent rather than a substitute for it: a session that ends by treating "I wanted Y" as "the system should be Y" has laundered drift as surely as a plan that rewrites the intent it serves.

## Sources and decision context

- [Agentic Praxis](foundation.md): the foundation this principle belongs to.

Moved verbatim from the doctrine README into its own record before the
doctrine's first merge, adding only the "What intent is" heading. The change
records below were written when this text was a section of the README.

### Amendment: human intent (2026-12-08)

Immediately after endorsing the foundation, the operator identified human intent as the doctrine's first defensible principle, worth its own section, and worked through what intent is. The amendment moves the foundation's intent sentences into a new "Human intent" subsection, changing only "Its" to "The doctrine's", and adds three paragraphs: intent as a container described at the level of goals, rules, and structure rather than parameters; invariants as rare, paradigm-grounded exceptions; and loose coupling justified by the lossiness of codification. The foundation's first two paragraphs and the export stance are unchanged. Accepting it makes the principle referenceable and gives a working test for intent versus specification; rejecting it leaves "intent as a first-class primitive" undefined. How intent changes (directions, coherence checks, accountability, slack accounting, colocation) is a separate increment. Source: operator turns after H14 in session `389af9a9-3842-4595-afe8-046b3ba9a521`; the Scott quotation was supplied by the operator from the text. Endorsed as an exact change record and diff in the same session.

### Amendment: changing intent (2026-12-08)

Having defined intent, the operator worked through how it changes: drift as a given, the two risks an intent subsystem introduces, changes as events that trigger coherence checks, intent moving before or after its system, particular scrutiny for agent-proposed changes, and clarification independent of either. The amendment adds a "Changing intent" subsection after "Human intent"; all existing text is unchanged. Accepting it gives intent changes a defined lifecycle; rejecting it leaves amendment semantics to Technē's local convention, which the doctrine is meant to contain. Source: operator turns after H14 in session `389af9a9-3842-4595-afe8-046b3ba9a521`. Endorsed as an exact change record and diff in the same session.

### Amendment: accountability for intent changes (2026-12-08)

The operator set the minimum contents of an intent change, including slack accounting, and located accountability in ownership by the approving principal rather than in enforcement, because no mechanism can distinguish careful approval from careless. Review is made sustainable through small increments, formality scaled to zoom level, and sideband audit scaled to how far intent sits from its system. The amendment adds an "Accountability for intent changes" subsection after "Changing intent"; all existing text is unchanged. Rejecting it leaves intent changes without a stated owner or minimum record. Source and endorsement as above.

### Amendment: recording intent (2026-12-08)

The operator generalized four principles from Technē's ratified-intent system and record convention into the doctrine: the boundary between governing text and what explains it, endorsement as distinct from ordinary approval, a single canonical home, and exact-diff approval. The amendment adds a "Recording intent" subsection after "Accountability for intent changes"; all existing text is unchanged. Technē's mechanics (authoring template, blind synthesis, branch-local authority and merge adoption, path protection, grading) remain Technē's embodiment. Source: operator turns in session `389af9a9-3842-4595-afe8-046b3ba9a521`. Endorsed as an exact change record and diff in the same session.

### Amendment: intent and plans (2026-12-08)

The operator distinguished principal intent from the plans that fulfill it: plans may contain intent but are not intent, the separation is a form of slack, and principal intent is designated and qualified wherever it lives, with weight raised only by the principal's endorsement. The amendment adds an "Intent and plans" subsection after "Recording intent"; all existing text is unchanged. Rejecting it leaves endorsed requirements indistinguishable from intent, the failure that let a skimmed requirement be laundered into apparent intent. Source: operator turns in session `389af9a9-3842-4595-afe8-046b3ba9a521`. Endorsed as an exact change record and diff in the same session.

### Amendment: system intent vs. delegation intent (2026-12-09)

Recording a per-session binding of verbatim intent as a problem-shapes tool exposed a coherence gap: "What intent is" defines intent as timeless, while the intent a session binds is point-in-time. The operator resolved it by distinguishing system intent, durable statements of what should be true, from delegation intent, the principal's expectations of a delegate for one unit of work. The amendment adds a "System intent vs. delegation intent" subsection after "Intent and plans"; all existing text is unchanged. Rejecting it leaves the doctrine's definition excluding intent its own tools depend on. Source: operator turns in session `389af9a9-3842-4595-afe8-046b3ba9a521`. Endorsed as an exact change record and diff in the same session.
