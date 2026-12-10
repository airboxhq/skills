# AGENTS.md

This repository holds skills for AI coding agents that add Airbox, the WhatsApp and Instagram messaging API, to a project.

- To add WhatsApp or Instagram messaging to a project, follow `skills/airbox-setup/SKILL.md`.
- `skills/airbox-setup/SKILL.md` is a copy of https://airboxhq.dev/agent-setup/SKILL.md, which is built from the Airbox docs. A fix goes into the docs, and the copy follows.
- Each skill is `skills/<name>/SKILL.md`, with `name` and `description` in its front matter.
- `plugin.json` describes the bundle as an Agent Plugin, and `.claude-plugin/` as a Claude Code plugin and marketplace. Keep their names, versions and descriptions the same.
- The API: https://airboxhq.dev/llms.txt indexes the docs, https://airboxhq.dev/llms-full.txt holds them in one file, and https://airboxhq.dev/openapi.json describes every endpoint.
