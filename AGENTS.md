# AGENTS.md

This repository holds skills for AI coding agents that add Airbox, the WhatsApp and Instagram messaging API, to a project.

- To add WhatsApp or Instagram messaging to a project, follow `skills/airbox-setup/SKILL.md`.
- To receive Airbox's webhooks, follow `skills/airbox-webhooks/SKILL.md`.
- To write to WhatsApp customers outside the 24-hour window with templates, follow `skills/airbox-templates/SKILL.md`.
- Each `SKILL.md` is a copy of the one the Airbox site builds from its docs: https://airboxhq.dev/agent-setup/SKILL.md for `airbox-setup`, https://airboxhq.dev/agent-skills/<name>/SKILL.md for the others. A fix goes into the docs, and the copies follow.
- Each skill is `skills/<name>/SKILL.md`, with `name` and `description` in its front matter.
- `plugin.json` describes the bundle as an Agent Plugin, and `.claude-plugin/` as a Claude Code plugin and marketplace. Keep their names, versions and descriptions the same.
- `.mcp.json` connects the Claude Code plugin to Airbox's MCP server at https://mcp.airboxhq.dev/mcp, which signs in with OAuth.
- The API: https://airboxhq.dev/llms.txt indexes the docs, https://airboxhq.dev/llms-full.txt holds them in one file, and https://airboxhq.dev/openapi.json describes every endpoint.
