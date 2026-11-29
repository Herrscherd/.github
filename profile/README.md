<h1 align="center">Herrscher</h1>

<h3 align="center">A self-hosted harness for running fleets of AI coding agents.</h3>

A session is a conversation, an agent and an isolated git worktree. It is supervised, so it survives a restart. It has a memory, so it knows what happened last week. It can hand work to another session, on another model vendor, without you in the middle.

You talk to it from Discord, from Telegram, from the terminal UI that ships in the binary, or from a gateway you write yourself. Everything around the core is a plugin behind a port, compiled into a single Go binary.

Start with [**herrscher**](https://github.com/Herrscherd/herrscher).

### Plugins

| Port | Plugins |
|---|---|
| Backend | [claude](https://github.com/Herrscherd/herrscher-claude-backend), [codex](https://github.com/Herrscherd/herrscher-codex-backend), [cursor](https://github.com/Herrscherd/herrscher-cursor-backend), [antigravity](https://github.com/Herrscherd/herrscher-antigravity-backend), [grok](https://github.com/Herrscherd/herrscher-grok-backend), [pixellab](https://github.com/Herrscherd/herrscher-pixellab-backend) |
| Gateway | [discord](https://github.com/Herrscherd/herrscher-discord-gateway), [telegram](https://github.com/Herrscherd/herrscher-telegram-gateway) |
| Memory | [obsidian](https://github.com/Herrscherd/herrscher-obsidian-memory), [llm-extractor](https://github.com/Herrscherd/herrscher-llm-extractor), [jev-compactor](https://github.com/Herrscherd/herrscher-jev-compactor) |
| Conversation | [orchestrator](https://github.com/Herrscherd/herrscher-orchestrator) |
| Forge | [github](https://github.com/Herrscherd/herrscher-github-forge) |
| Skills | [superset-skills](https://github.com/Herrscherd/herrscher-superset-skills) |

### Foundations

| Repo | Role |
|---|---|
| [herrscher-contracts](https://github.com/Herrscherd/herrscher-contracts) | the shared ABI: ports, envelopes, plugin manifest |
| [herrscher-transport](https://github.com/Herrscherd/herrscher-transport) | carries the ports over gRPC, with NATS for discovery |
| [dctl](https://github.com/Herrscherd/dctl) | dependency-free Discord client for Go |
| [tgctl](https://github.com/Herrscherd/tgctl) | dependency-free Telegram Bot API client for Go |

<sub>Made by <a href="https://vskstudio.fr">VSK Studio</a>.</sub>
