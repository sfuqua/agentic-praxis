# Agentic Praxis

Cross-project engineering doctrine and portable practice plugins by Steven
Fuqua — distilled from nine months of building and iterating on a personal
agentic harness on top of the GitHub Copilot CLI and Claude Code.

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
- [Problem Shapes (`problem-shapes.md`)](plugins/doctrine/problem-shapes.md) —
  recurring failure modes in agentic projects (blurred intent vs. prose,
  sacrificed quality dimensions, mirage requirements) and how I've been
  approaching them.

## Installing `doctrine@praxis`

This repository is a dual-host plugin marketplace (`praxis`) for GitHub Copilot
CLI and Claude Code:

```text
/plugin marketplace add sfuqua/agentic-praxis
/plugin install doctrine@praxis
```

## What's next

Right now this repository is an initial port of guidance from my personal
harness, and I intend to build it up over time. Future topics of interest
include continuous self-improvement (kaizen), portable tools for managing
intent, and shell safety if I can figure out how to disentangle it from my own
workflows.

## Licensing

Doctrine prose is licensed under **CC-BY-4.0**; plugins, skills, manifests, and
code are licensed under **MIT**. See [LICENSE.md](LICENSE.md).
