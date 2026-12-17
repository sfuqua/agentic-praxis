# Agentic Praxis

> ***praxis*** *(n.)* — the practical application of an art, science, or skill;
> or, in this case, what happens when you spend nine months drowning
> yourself in organizational psychology, systems theory, cybernetics, and
> urban planning literature as a hobby while also maintaining AI tools.

Underneath the dramatic nouns, this is a set of cross-project engineering
notes and agentic plugins by Steven Fuqua, distilled from building and
iterating on a personal agentic harness on top of the GitHub Copilot CLI
and Claude Code, presented from a systems lens with the aim of cultivating
sustainable, resilient engineering practices that keep human creativity
centered and in the driver's seat.

Read the doctrine directly as a field manual, adapt what fits your environment,
or install `doctrine@praxis` so your harness can pull the relevant records into
sessions on demand.

## Doctrine

The canonical doctrine lives in `plugins/doctrine/` so the installable plugin
ships the exact source of truth:

- [Foundation (`foundation.md`)](plugins/doctrine/foundation.md) — sustainable
  engineering and [dancing with the agentic system](https://donellameadows.org/archives/dancing-with-systems/),
  along with observations over time on negative space and slack.
- [Human Intent (`human-intent.md`)](plugins/doctrine/human-intent.md) — the
  doctrine's first principle: what intent is, how it changes without laundering
  drift, accountability for amendments, and how intent separates from plans and
  per-session delegation.
- [Operational Safety (`operational-safety.md`)](plugins/doctrine/operational-safety.md) —
  safe unsupervised execution under the principal's identity: layered defense
  with sandboxing as a backstop, fail-closed deterministic guardrails, facts
  vs. policy, gate sovereignty, and earned autonomy.
- [Problem Shapes (`problem-shapes.md`)](plugins/doctrine/problem-shapes.md) —
  recurring failure modes in agentic projects (blurred intent vs. prose,
  sacrificed quality dimensions, mirage requirements) and how I've been
  approaching them.
- [System Capabilities (`system-capabilities.md`)](plugins/doctrine/system-capabilities.md) —
  what adopting this repo's philosophy means at a system level for a project or
  an organization: the capabilities an adopting environment is expected to
  answer, and the personal workflow choices left in negative space.

## Authorship and ratification

The doctrine prose here is often — though not always — agentically drafted
into raw material from elenctic interviews, then sculpted to my taste until it
is in my voice and ready for my endorsement. I do not ship governing intent
without carefully reading every word, supplying my own verbatims and inline
edits, and stamping it as ratified or endorsed only when I have no further
notes and stand behind it completely.

## Installing `doctrine@praxis`

`doctrine@praxis` is pure markdown — no hooks or applied policy — so it can be
adopted alongside any existing governance or enforcement stack. It exists as a
plugin purely so the docs become discoverable by agents when installed.

### Personal / global install (marketplace)

This repository is a dual-host plugin marketplace (`praxis`) for GitHub Copilot
CLI and Claude Code:

```text
/plugin marketplace add sfuqua/agentic-praxis
/plugin install doctrine@praxis
```

### Repository-level hosting (pinned submodule + `--plugin-dir`)

When a repository itself intends to align with Agentic Praxis, you can mount
this repository as a git submodule (for example at `praxis/`) and load
`praxis/plugins/doctrine` live via `--plugin-dir` in your session launcher —
the pattern I am using in my personal projects:

```text
copilot --plugin-dir ./praxis/plugins/doctrine
claude --plugin-dir ./praxis/plugins/doctrine
```

Why pin at the repository level:

- **Explicit revision control:** the repository pins the exact doctrine revision
  it was aligned against, so upstream amendments do not silently move the
  goalposts between sessions.
- **No routine context bloat:** keep root `AGENTS.md` pointed at the
  repository's own canonical intent home, anchor that intent framework's
  meta-record in `praxis/plugins/doctrine/`, and let `--plugin-dir` keep the
  `doctrine` skill ambiently available on demand.
- **Bring your own enforcement:** the repository adopts the doctrine fence
  without pulling in runtime hooks or colliding with its own tooling.

## What's next

Right now this repository is an initial port of guidance from my personal
harness, and I intend to build it up over time. Future topics of interest
include continuous self-improvement (kaizen) and portable tools for managing
intent.

## Licensing

Doctrine prose is licensed under **CC-BY-4.0**; plugins, skills, manifests, and
code are licensed under **MIT**. See [LICENSE.md](LICENSE.md).
