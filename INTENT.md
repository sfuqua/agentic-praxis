---
kind: governance-record
status: ratified
last_reviewed: 2026-12-13
last_updated: 2026-12-13T10:05:19Z
last_updated_by_session: 3b60567a-2e7b-43cf-949e-17a277282112
description: >-
  Repository-level intent lighthouse for sfuqua/agentic-praxis: canonical public
  home for Steven's agentic engineering doctrine and environment-agnostic
  practice plugins.
---

# Agentic Praxis Repository Intent

## Governing text

`agentic-praxis` is the canonical public home for Steven Fuqua's cross-project
agentic engineering doctrine and environment-agnostic practice plugins,
distributed through the `praxis` dual-host marketplace (GitHub Copilot CLI and
Claude Code).

### Invariants

- **Single canonical home:** Each doctrine record lives once, inside the plugin
  that distributes it (`plugins/doctrine/`), with no build-copied duplicates in
  this repository.
- **No inverted dependency on a private harness:** Reference implementations
  (such as Technē) consume this repository; this repository never depends on
  private repository paths, internal issue trackers, or harness-private tools.
- **Environment-agnostic practice:** Plugins and skills here are authored to be
  portable and adaptive across harnesses. Harness-specific runtime code, hooks,
  and SDK plumbing belong in dedicated kit/SDK repositories or adopting
  harnesses.
- **Verifiable, honest grounding:** Doctrine claims cite external, verifiable
  sources — preferring literature the author has read or is familiar with — and
  preserve authentic amendment provenance without leaking private context.
- **Offered, not imposed:** Everything published here is offered as earned
  experience for adopting projects to adapt, not imposed as universal law.

### Negative space

This repository deliberately leaves harness-specific enforcement, hook wiring,
web publishing (such as a `sariph.net` reading lens), and project-local
governance records to adopting environments.

## Sources and decision context

- [Agentic Praxis doctrine](plugins/doctrine/README.md)
- [Doctrine folder intent](plugins/doctrine/INTENT.md)

Created when migrating the doctrine out of Technē into standalone public custody
in session `3b60567a-2e7b-43cf-949e-17a277282112` (2026-12-13).
