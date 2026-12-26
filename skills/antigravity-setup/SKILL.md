---
name: antigravity-setup
description: "Analyze the current codebase and recommend tailored Antigravity rules (AGENTS.md and .agents/rules/), skills, and MCP servers. Use automatically when setting up a new project, configuring workflows, auditing repo tooling, starting work in a repo lacking AGENTS.md or .agents/ config, or hitting repeated setup friction."
---

Inspect the project structure, dependencies, and config files, then recommend:
1. The top 1-2 `AGENTS.md` or `.agents/rules/*.md` rules for this stack.
2. Useful Antigravity skills for repetitive tasks in this repo.
3. Relevant MCP servers to connect.
Keep recommendations short, specific to this repo, and ready to apply.