---
kind: governance-record
status: ratified
last_reviewed: 2026-12-16
last_updated: 2026-12-17T04:55:24Z
last_updated_by_session: ec160fc2-f635-4e10-a97a-51ae8931aecb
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

### References

- [Agentic Praxis](foundation.md): the foundation this catalog belongs to.
- [Human intent](human-intent.md) and [Operational safety](operational-safety.md): the principles these entries' tools serve.
- James C. Scott, *Seeing Like a State: How Certain Schemes to Improve the Human Condition Have Failed* (Yale University Press, 1998) — *metis*, legibility, and why walling context off to force emergent behavior can backfire.
- Louis Claxton (Anthropic), [*The AI-native SDLC playbook*](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) (2026) — convergent practice pairing version-controlled, human-reviewed `intent.md` files with operational instruction files and hook gates.
- Peter Naur, "Programming as Theory Building," *Microprocessing and Microprogramming* 15(5), 1985 — influence on avatar definitions serving as sticky notes that rebuild the operator's theory.

### Amendments

- **Origin — first two problem shapes (2026-12-08):** Framed each entry as an observed problem rather than its answering principle, covering *agentic prose blurring with endorsed intent* and *sacrificed quality dimensions* (initially framed as advocates). Session `389af9a9-3842-4595-afe8-046b3ba9a521`.
- **Avatar refinement (2026-12-11):** Renamed the advocate pattern to *avatar* while designing a first reference-implementation avatar, sharpening its adjudication-only role, sticky-note definition, and goal-fitted bar. Session `e6d94842-53a2-4911-8f30-270ca5bb6ffa`. Deliberately left open: how a session interacts with an avatar's verdict and whether it binds.
- **Localized intent synthesis, endorsement seams, and mirage requirements (2026-12-12):** Added `Localized INTENT.md synthesis` and `Explicit endorsement seams` to the first shape, and added the third problem shape on mirage requirements and assumed authority. Session `704fa93d-4664-41d9-9f94-fb5412887a19`.
- **Anthropic AI-native SDLC exemplar (2026-12-12):** Added the verified external citation to Claxton's *The AI-native SDLC playbook* under `Localized INTENT.md synthesis`. Session `f7ba3be2-ca79-4379-9ce7-65669ffe6fea`.
- **References and concise amendments (2026-12-16):** Structured `Sources and decision context` into references and concise amendments (`sfuqua/agentic-praxis#9`). Session `ec160fc2-f635-4e10-a97a-51ae8931aecb`.
