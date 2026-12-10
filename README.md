# Airbox skills

Skills for AI coding agents that add [Airbox](https://airboxhq.dev), the WhatsApp and Instagram messaging API, to a project.

- **airbox-setup**: installs the SDK for the project's stack, reads the key from `AIRBOX_API_KEY`, sends a message on the simulator and adds a webhook route that checks signatures.

## Install

```sh
npx skills add airboxhq/skills
```

In Claude Code:

```text
/plugin marketplace add airboxhq/skills
/plugin install airbox@airboxhq
```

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
