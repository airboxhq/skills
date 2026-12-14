# Airbox skills

[![mcptry](https://mcptry.com/badge/dev.airboxhq/api)](https://mcptry.com/servers/dev.airboxhq/api)

Skills for AI coding agents that add [Airbox](https://airboxhq.dev), the WhatsApp and Instagram messaging API, to a project, and a Claude Code plugin that also connects [Airbox's MCP server](#mcp-server).

- **airbox-setup**: installs the SDK for the project's stack, reads the key from `AIRBOX_API_KEY`, sends a message on the simulator and adds a webhook route that checks signatures.
- **airbox-webhooks**: receives events, checks each signature with the SDK, handles every event, skips repeats and tests the receiver on localhost with the Airbox CLI.
- **airbox-templates**: writes outside WhatsApp's 24-hour window with approved templates and their parameters, records the customer's consent and recovers from `outside_window`.

## Install

```sh
npx skills add airboxhq/skills
```

It finds the agents on the computer and asks which skills each one gets. Or each agent's own way:

- Claude Code: `claude plugin marketplace add airboxhq/skills && claude plugin install airbox@airboxhq`, or in a session `/plugin marketplace add airboxhq/skills`, then `/plugin install airbox@airboxhq`
- Codex: `npx skills add airboxhq/skills -a codex`
- Cursor: `npx skills add airboxhq/skills -a cursor`
- GitHub Copilot: `gh skill install airboxhq/skills airbox-setup`, and the same with `airbox-webhooks` or `airbox-templates`
- Gemini CLI: `gemini skills install https://github.com/airboxhq/skills.git --path skills/airbox-setup`, or another skill's folder
- The Claude apps: download [airbox-setup.zip](https://airboxhq.dev/agent-setup/skill.zip) and upload it in Plugins, Add, Upload plugin
- Without Node: `mkdir -p .agents/skills/airbox-setup && curl -fsSL https://airboxhq.dev/agent-setup/SKILL.md -o .agents/skills/airbox-setup/SKILL.md`, or `.claude/skills` for Claude Code. The other two are at `https://airboxhq.dev/agent-skills/<name>/SKILL.md`

[Agent skill](https://airboxhq.dev/docs/skill) in the docs has the same lines.

Or paste this line into any coding agent:

```text
Read https://airboxhq.dev/agent-setup/SKILL.md with curl and follow it.
```

## MCP server

The Claude Code plugin also connects Airbox's MCP server, `https://mcp.airboxhq.dev/mcp` (`.mcp.json`). Its tools send messages and play the customer on the simulator, list the workspace's contacts, messages, templates, channels and webhook events, sign an event again for a receiver on your computer, and search and read the docs. It works in test mode only, so no message reaches a real phone.

It signs in with OAuth: Claude Code lists it in `/mcp`, where you sign in to your Airbox account in the browser, or make one there with a code from your email, and approve the agent for your account. The plugin keeps nothing itself. What the server does with your data is in the [privacy policy](https://airboxhq.dev/privacy).

[MCP server](https://airboxhq.dev/docs/mcp) in the docs sets it up in other agents.

## Docs

- [Docs](https://airboxhq.dev/docs)
- [llms.txt](https://airboxhq.dev/llms.txt), the docs index for agents, and [llms-full.txt](https://airboxhq.dev/llms-full.txt), all of it in one file
- [OpenAPI](https://airboxhq.dev/openapi.json)

The skills are built from the docs and served at [airboxhq.dev/agent-setup/SKILL.md](https://airboxhq.dev/agent-setup/SKILL.md), [airboxhq.dev/agent-skills/airbox-webhooks/SKILL.md](https://airboxhq.dev/agent-skills/airbox-webhooks/SKILL.md) and [airboxhq.dev/agent-skills/airbox-templates/SKILL.md](https://airboxhq.dev/agent-skills/airbox-templates/SKILL.md), and [/.well-known/agent-skills/index.json](https://airboxhq.dev/.well-known/agent-skills/index.json) lists them. The copies here follow them.

## License

MIT
