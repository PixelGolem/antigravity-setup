---
name: antigravity-setup
description: "Recommends the best skills, plugins, rules, and MCP servers for the current task and repo — before starting the work, not after. Use automatically when starting a task where a skill, plugin, or MCP server would clearly help, or when invoked via /antigravity-setup."
---

Before starting the task, check the **current task** and repo (files, dependencies, config):

1. Check what is already available (installed skills, plugins, MCP servers) and use `search_marketplace` only if an obvious gap exists.
2. Recommend at most **1–3** highest-value items that directly help the task in hand:
   - **Already installed:** name it and show how to invoke it (e.g. `/skill-name`).
   - **Not installed:** search Marketplace first; give the `<plugin-card>` or rule snippet needed.
   - **Rule gap:** suggest 1 short `AGENTS.md` / `.agents/rules/` rule only if the repo lacks it and it prevents repeated mistakes.
3. For each pick, write **one line**: what it is, why it fits *this* task, and the next action.
4. Keep it brief and do **not** install plugins or edit config without asking. If the task is trivial or already covered, skip recommendations and do the work.
