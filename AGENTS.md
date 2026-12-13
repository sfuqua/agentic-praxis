# Working in `agentic-praxis`

This repository is governed by [human intent](INTENT.md); breaks with its theory
require a human-endorsed amendment.

- **Dual-host marketplace parity:** Keep `.github/plugin/marketplace.json` and
  `.claude-plugin/marketplace.json` (and each plugin's `plugin.json` and
  `.claude-plugin/plugin.json`) aligned whenever plugins are added or updated.
- **Self-contained citations:** Keep links and external citations self-contained
  and publicly resolvable.
- **Folder lighthouses:** Pair each plugin under `plugins/` with its own
  `INTENT.md` and an `AGENTS.md` pointer line.
