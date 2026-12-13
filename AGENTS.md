# Working in `agentic-praxis`

This repository is governed by [human intent](INTENT.md); breaks with its theory
require a human-endorsed amendment.

- **Doctrine authoring:** Read [plugins/doctrine/AGENTS.md](plugins/doctrine/AGENTS.md)
  and [plugins/doctrine/INTENT.md](plugins/doctrine/INTENT.md)
  before modifying any doctrine record. Governing text changes require explicit
  human endorsement as an exact diff.
- **Dual-host marketplace parity:** Keep `.github/plugin/marketplace.json` and
  `.claude-plugin/marketplace.json` (and each plugin's `plugin.json` and
  `.claude-plugin/plugin.json`) aligned whenever plugins are added or updated.
- **Public hygiene:** Never introduce private repository relative links,
  internal issue numbers, or private-harness assumptions. Every external
  citation must resolve publicly.
- **Folder lighthouses:** Each plugin under `plugins/` carries its own
  `INTENT.md` paired with an `AGENTS.md` pointer line.
