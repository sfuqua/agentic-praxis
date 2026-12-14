---
kind: governance-record
status: ratified
last_reviewed: 2026-12-12
last_updated: 2026-12-14T04:25:54Z
last_updated_by_session: b599a8d1-87e5-470f-9789-2df41a3603cd
description: >-
  Recurring problems recognized in agentic projects and the tools reached for
  when meeting them, with what each tool guards and what it can introduce.
---

# Problem Shapes

> *Note on voice:* Unlike the third-person principle records, this catalog is
> written in the first person by design — it records lived practitioner craft
> as the author encounters recurring problems and chooses tools to meet them:
> the *metis* the [foundation](foundation.md) describes the doctrine as
> distilled from.

## Governing text

### Agentic prose and endorsed intent blur together

**When I encounter** a project where the line between agentic prose and endorsed intent can blur, coupled with how hard it can be to notice my own attention and cognitive engagement slipping,

**I reach for:**

- **Enforced review on governing prose** through harness hooks such as `preToolUse` and `permissionRequest`. Any script that would modify governing intent is statically classified, deterministically blocked, or caught by adversarial review gates, and sandbox policies covering governing documents are worth considering (see [operational safety](operational-safety.md)). *[the line]*
- **A hard cap on standard amendments of four paragraphs,** so I can hold the theory and must read in full. Verbatim relocation is the usual exception. *[attention]*
- **Building a system piecemeal,** through amendments, even rapid-fire ones, rather than producing a whole document at once. *[attention]*
- **Instruction files that make intent explicit:** intent is always described as such, and anything not designated as intent is not intent. *[the line]*
- **Intent as king in workflows,** across planning, implementation, and adversarial review. *[both]*
- **Binding at least one sentence of verbatim intent per session,** existing or new, as grounding for my expectations of that session. *[both]*
- **Bound intent that reaches subagents,** through a canonical location set by tooling. The agent finds upstream sources of truth, including more intent, and exposes them to the session's graph as formal session artifacts. *[the line]*
- **Localized `INTENT.md` synthesis:** folder-scoped governing intent, portable in format and ceremony, paired as a general convention with an `AGENTS.md` pointer line — cleanly separating `README.md` (orientation), `AGENTS.md` (how to work in the folder), and `INTENT.md` (why the folder exists, its goals, invariants, and negative space). Amendments act like ADR entries that fold into a live, ratifiable synthesis rather than an append-only decision log. Local intent may deviate from upstream intent when it explicitly names the break, its own first principles and reason, and the forecast or revisit condition that keeps the exception valid. Convergent industry practice independently reaches this same split — for example, Anthropic's [*The AI-native SDLC playbook*](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) (Louis Claxton, 2026) pairs version-controlled, human-reviewed `intent.md` files with operational `CLAUDE.md` instruction files and hook-enforced gates. *[the line]*
- **Explicit endorsement seams in unclear-hygiene surfaces:** whenever a snippet or blockquote of intent is placed in a shared or agent-maintained surface (such as an issue, work-item comment, or README), mark the seam explicitly — naming the endorsing principal, session or context, and date — and visibly separate verbatim endorsed intent from inferred intent, which must carry its falsifiable grounding. *[the line]*

**It can introduce** gate fatigue, since a hook is only as good as the attention behind it; ceremony creep, as small decisions start asking for ratification; and false assurance from a rhythm of small endorsements, which can feel like engagement long after reading has turned into skimming.

### A dimension I care about is being sacrificed for others

**When I start to observe** quality failures in subsystems or dimensions I care about, I first ask whether it is a general problem in the system or a *dimension* being sacrificed by the agentic system in favor of others it is optimizing instead. Quality is a behavioral outcome of the agent's priors, the context available to it, how I phrased the request, and where my own attention and priorities sit at the moment. Isolating what draws attention away is close to impossible, and maintaining agents' attention on *only* what "matters" takes unnatural walls in their context. Walling context off is the high-modernist trap (Scott, *Seeing Like a State*, 1998) of organizing away an emergent behavior: walls are as likely to regress something else, and tomorrow may want different walls, so walls were never the answer.

Examples might include: inconsistent or low quality documentation; failure to reuse existing subsystems properly; architecture or API design that drifts from my taste in concrete ways; brittle tests, duplication, or other smells that increase frequency and cost of rework.

**I reach for:**

- **A diagnosis first:** a general quality problem gets a general fix; only a sacrificed dimension earns an avatar.
- **Deterministic gates:** lint rules, static analysis, and build tools, at the cost of longer builds and noisy failures that take additional passes and context to resolve when an agent hits them.
- **An avatar in the room:** another agent that cares about almost nothing but that subsystem or dimension, present for every relevant change. It is a counterbalance placed tangibly on the board; a value that existed only in global instructions or prompts is a goal without a feedback loop.
  - **It adjudicates, never executes:** it interprets my written intent for that dimension and represents me, so no goal of its own competes with the dimension it protects, unlike a working session reviewing through lenses. Its verdict is a forecast of my reaction — "I'm not confident you would be excited to review this yet" — that says where the trouble lies and whether it rests on written intent or on taste, even when it cannot say exactly what is wrong. An agent often realigns from that nudge alone; the avatar gives it before I have to.
  - **It learns from my verdicts:** fitted closely to one dimension's examples, it should know my taste there better than any generalist; each time I overrule it or catch what it passed is a lesson for its definition, and if it stops earning its place, I remove the channel.
  - **Its definition is governed intent:** written for me as much as for the agent, it names its scope and leaves sticky notes — links to the intent it upholds, the issues, battle scars, and examples — so that rereading it rebuilds my theory of the dimension. Its bar is fitted to the goal, not the current state: in an unsatisfactory system it holds and ratchets the bar, through a rework it grounds each phase in the goal, and notes that served a transition are pruned when it ends.
  - **A lighter generalist:** guidance on that dimension drops to one line naming that it has an avatar, instead of being restated thirty ways in one reviewer.

Trade-offs between avatars are deliberately left open and evaluated with each new avatar: adding one is a shock to the system, and its new dynamic equilibrium, including any overcorrection, has to be observed in practice.

**It can introduce** avatars who die on hills unhelpfully; findings discounted as "just the avatar's job," by the generalist or by me; a generalist that treats the dimension as someone else's job; and complacency, as a first line of defense that usually passes teaches me to stop reading.

### Downstream work collides with mirage requirements and assumed authority

**When I encounter** a collaborative (team, cross-team, OSS) or brownfield environment where specifications, READMEs, or multi-layer plans carry assumed authority by default — even when agent-authored without disclosure, or when requirements have outlived the rationale that produced them — and an agent or reviewer treats a downstream choice as an immutable invariant,

**I reach for:**

- **Building lighthouses and clearing fog:** establishing explicit, attributable intent records (`INTENT.md` or endorsed seams) as known-good landmarks rather than assuming existing prose speaks for an accountable human.
- **An intent specialist in the room:** a read-only auditor uninterested in aesthetics or architecture, whose job is to pull the thread on load-bearing constraints to find firm ground — distinguishing verifiably endorsed human invariants from inferred constraints (with falsifiable grounding), mirage requirements (asserted invariants with no recoverable human weight), and drift.
- **Named deviations that invite defense:** when a proposal intentionally bends or breaks an upstream rule, naming the break, stating the proposal's own first principles and revisit condition, and tagging the upstream owner so they can defend the claim or yield a non-invariant.
- **Escalating multi-principal authority conflicts:** recognizing that not all human intent carries equal authority, weight, or context; when conflicts arise across principals or sources, surfacing them to the current human operator for an informed decision rather than silently resolving them.

**It can introduce** epistemic pedantry when ordinary plan slack is challenged as unverified; friction with upstream owners who read "where is the weight behind this?" as adversarial; and over-reliance on formal provenance where informal team alignment was already working.

## Sources and decision context

- [Agentic Praxis](foundation.md): the foundation this catalog belongs to.
- [Human intent](human-intent.md) and [Operational safety](operational-safety.md): the principles these entries' tools serve.

Each entry names a problem as observed, not the principle reached in response,
so the catalog does not answer a problem by pointing back at the doctrine.

The first entry originated in session `389af9a9-3842-4595-afe8-046b3ba9a521`.
An earlier draft framed the problem as agents rewriting governing intent; the
operator rejected it as easily solved by hooks, then as circular, and named
the problem as the blur between agentic prose and endorsed intent, coupled with
unnoticed slipping of attention. The toolbox is the operator's; the tags and
the risk line were proposed in session. The operator endorsed this exact text
in the same session.

The second entry originated in the same session. It began as specialist
"defender" reviewers for subsystems and was reframed by the operator as
an attention problem: a dimension sacrificed by an agentic system optimizing
others, answered by adding an advocate rather than walling context. The
problem statement, examples, and the diagnosis, deterministic-gate, advocate,
and lighter-generalist tools are the operator's; the non-execution rationale,
the risk line, and the left-open trade-offs paragraph were shaped in session. The operator
endorsed this exact text in the same session.

The advocate's sub-bullets and the second entry's risk line were revised in
session `e6d94842-53a2-4911-8f30-270ca5bb6ffa`, while designing a reference
implementation's first avatar, and the operator renamed the advocate an avatar.
The operator described the avatar as interpreting written intent while representing the
operator, its verdict as a forecast of the operator's reaction, its definition
as sticky notes that rebuild the operator's theory, and its bar as fitted to the goal rather than the current
state. The tap-in mechanism and an overrule clause were cut as implementation
choices. The operator endorsed this exact text in the same session.

Deliberately left open: how a session interacts with an avatar's verdict,
including whether it binds; each implementation decides.

### Amendment: localized intent synthesis, endorsement seams, and mirage requirements (2026-12-12)

**What exposed the gap:** Collaborative brownfield work where an agent countered a downstream architectural proposal by citing an upstream specification's asserted invariants, which on inspection lacked recoverable human weight or rationale — exposing how collaborative and brownfield READMEs, specs, and multi-layer plans carry assumed authority even when agent-authored without disclosure. Alongside this, trialing localized folder-level intent (`INTENT.md`) surfaced the need to separate orientation (`README.md`), operational rules (`AGENTS.md`), and folder-scoped governing theory (`INTENT.md`), and to mark explicit endorsement seams when snippets land in mixed-hygiene surfaces.

**What changes and what remains unchanged:** Adds two tools (`Localized INTENT.md synthesis` and `Explicit endorsement seams in unclear-hygiene surfaces`) to *"Agentic prose and endorsed intent blur together"* and adds a third problem shape, *"Downstream work collides with mirage requirements and assumed authority."* Existing problem shapes, tools, risk lines, and `human-intent.md` remain unchanged.

**Consequences:** Accepting makes the portable `INTENT.md` trial, unclear-hygiene attribution seam, and firm-ground intent-specialist pattern part of this cross-project doctrine, giving reference implementations a grounded upstream anchor. Rejecting leaves localized intent and mirage-requirement auditing as unanchored local experiments.

**Evidence:** Operator design dialogue and bound session intent in session `704fa93d-4664-41d9-9f94-fb5412887a19` (2026-12-12). Endorsed as an exact change record and diff in the same session.

### Amendment: Anthropic AI-native SDLC exemplar (2026-12-12)

**What exposed the gap:** Independent convergence in Anthropic's [*The AI-native SDLC playbook*](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) (Louis Claxton, August 21, 2026) validates pairing version-controlled, human-reviewed `intent.md` files with operational instruction files and hook-enforced governance gates.

**What changes and what remains unchanged:** Adds that verified external citation to the `Localized INTENT.md synthesis` bullet. All existing problem shapes, tools, and risk lines remain unchanged.

**Consequences:** Anchors the doctrine's `INTENT.md` pattern in external literature; rejecting leaves the tool unlinked to its industry exemplar.

**Evidence:** Operator direction and live URL verification in session `f7ba3be2-ca79-4379-9ce7-65669ffe6fea` (2026-12-12). Endorsed as an exact change record and diff in the same session.
