# Agentic Praxis

Cross-project doctrine and environment-agnostic plugins for agentic engineering
by Steven Fuqua — informed by nine months of building and iterating on a
personal agentic harness on top of the GitHub Copilot CLI (and eventually Claude
Code).

Read the doctrine as a field manual, adapt what fits your environment, or
install `doctrine@praxis` so your agent harness can use it as grounding
doctrine.

## Doctrine

The canonical doctrine lives inside `plugins/doctrine/` so the installable
plugin ships the exact source of truth with no duplicate copies:

- [Foundation](plugins/doctrine/README.md) — sustainable engineering,
  negative space and slack, and the posture for applying the doctrine.
- [Human Intent](plugins/doctrine/human-intent.md) — human intent as a
  first-class primitive: what it is, how it changes, accountability, recording,
  plans, and system vs. delegation intent.
- [Problem Shapes](plugins/doctrine/problem-shapes.md) — recurring
  failure modes in agentic projects and the tools reached for when meeting them.

## Marketplace (`praxis`)

This repository is a dual-host plugin marketplace for GitHub Copilot CLI and
Claude Code.

| Plugin | Status | What it ships |
| --- | --- | --- |
| `doctrine@praxis` | v0.1.0 (pure markdown) | Canonical doctrine corpus plus a progressive-disclosure grounding skill (`skills/doctrine/SKILL.md`). Zero executable code or hooks. |
| `kaizen@praxis` | Planned | Continuous-improvement practices: environment-agnostic friction logging and retrospectives. |
| `intent@praxis` | Planned | Portable `INTENT.md` discovery, intent capture, and auditing for unanchored requirements. |

### Installing `doctrine@praxis`

**GitHub Copilot CLI & Claude Code:**

```text
/plugin marketplace add sfuqua/agentic-praxis
/plugin install doctrine@praxis
```

## Licensing

Dual-licensed: doctrine prose is **CC-BY-4.0**; plugins, skills, manifests, and
code are **MIT**. See [LICENSE.md](LICENSE.md).
