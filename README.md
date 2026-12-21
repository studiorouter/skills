# Studio Router Agent Skills & Claude Code Plugin

Agent skill and Claude Code plugin for [Studio Router](https://studiorouter.com) — generate and edit AI videos, images, and audio across multiple providers through one MCP server or REST API.

- **No subscriptions:** Pay-as-you-go prepaid credit; failed generations are free.
- **Transparent providers, zero generation markup:** Every job runs on the cheapest capable provider at provider cost (only a small top-up fee).
- **Agent-first:** Estimate prices, generate, manage projects, and reuse past media directly from Claude, ChatGPT, Claude Code, Codex, or any MCP client.

## Install the skill

```bash
npx skills add studiorouter/skills
```

Or with the GitHub CLI:

```bash
gh skill install studiorouter/skills
```

The same skill is also served directly at [studiorouter.com/SKILL.md](https://studiorouter.com/SKILL.md) and `https://studiorouter.com/.well-known/agent-skills/studiorouter/SKILL.md`.

## Install as a Claude Code plugin (skill + MCP)

In Claude Code:

```text
/plugin marketplace add studiorouter/skills
/plugin install studiorouter@studiorouter
```

Then run `/mcp`, select `studiorouter`, and sign in with your Studio Router account via OAuth.

## Connect via MCP in other apps

Studio Router's hosted remote MCP server (Streamable HTTP) is at:

```text
https://api.studiorouter.com/mcp
```

It supports OAuth sign-in or a Bearer API key (`Authorization: Bearer sr_live_…`).

For copy-paste setup instructions for Claude, ChatGPT, Claude Code, Codex, Cursor, Windsurf, OpenCode, and other MCP clients, see:

- [studiorouter.com/connect](https://studiorouter.com/connect)
- [studiorouter.com/agents](https://studiorouter.com/agents)

## REST API & discovery

- API docs: [studiorouter.com/docs](https://studiorouter.com/docs)
- Agent index: [api.studiorouter.com/llms.txt](https://api.studiorouter.com/llms.txt)
- Full agent guide: [api.studiorouter.com/llms-full.txt](https://api.studiorouter.com/llms-full.txt)
- OpenAPI schema: [api.studiorouter.com/openapi.json](https://api.studiorouter.com/openapi.json)
- Live model catalog: [api.studiorouter.com/v1/models](https://api.studiorouter.com/v1/models)

## Support & providers

- Support: [support@studiorouter.com](mailto:support@studiorouter.com)
- Run an API for video, image, or audio models and want to be listed? Email [providers@studiorouter.com](mailto:providers@studiorouter.com).

## License

[MIT](LICENSE)
