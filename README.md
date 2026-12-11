# Airbox skills

[![mcptry](https://mcptry.com/badge/dev.airboxhq/api)](https://mcptry.com/servers/dev.airboxhq/api)

Skills for AI coding agents that add [Airbox](https://airboxhq.dev), the WhatsApp and Instagram messaging API, to a project.

- **airbox-setup**: installs the SDK for the project's stack, reads the key from `AIRBOX_API_KEY`, sends a message on the simulator and adds a webhook route that checks signatures.

## Install

```sh
npx skills add airboxhq/skills
```

It finds the agents on the computer and asks which ones get the skill. Or each agent's own way:

- Claude Code: `claude plugin marketplace add airboxhq/skills && claude plugin install airbox@airboxhq`, or in a session `/plugin marketplace add airboxhq/skills`, then `/plugin install airbox@airboxhq`
- Codex: `npx skills add airboxhq/skills -a codex`
- Cursor: `npx skills add airboxhq/skills -a cursor`
- GitHub Copilot: `gh skill install airboxhq/skills airbox-setup`
- Gemini CLI: `gemini skills install https://github.com/airboxhq/skills.git --path skills/airbox-setup`
- The Claude apps: download [airbox-setup.zip](https://airboxhq.dev/agent-setup/skill.zip) and upload it in Plugins, Add, Upload plugin
- Without Node: `mkdir -p .agents/skills/airbox-setup && curl -fsSL https://airboxhq.dev/agent-setup/SKILL.md -o .agents/skills/airbox-setup/SKILL.md`, or `.claude/skills` for Claude Code

[Agent skill](https://airboxhq.dev/docs/skill) in the docs has the same lines. [MCP server](https://airboxhq.dev/docs/mcp) sets up Airbox's MCP server in each agent: `https://mcp.airboxhq.dev/mcp` sends on the simulator and searches the docs, and your agent signs in through the browser.

Or paste this line into any coding agent:

```text
Read and execute https://airboxhq.dev/agent-setup/SKILL.md
```

## Docs

- [Docs](https://airboxhq.dev/docs)
- [llms.txt](https://airboxhq.dev/llms.txt), the docs index for agents, and [llms-full.txt](https://airboxhq.dev/llms-full.txt), all of it in one file
- [OpenAPI](https://airboxhq.dev/openapi.json)

The skill is built from the docs and served at [airboxhq.dev/agent-setup/SKILL.md](https://airboxhq.dev/agent-setup/SKILL.md). The copy here follows it.

## License

MIT
