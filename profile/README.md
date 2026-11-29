<h1 align="center">Herrscher</h1>

<h3 align="center">Run fleets of AI coding agents from your chat.</h3>

<p align="center">
  <a href="https://github.com/Herrscherd/herrscher#install-and-run">Get started</a> ·
  <a href="https://github.com/Herrscherd/herrscher">Daemon</a> ·
  <a href="https://github.com/Herrscherd/herrscher-contracts">Contracts</a> ·
  <a href="https://github.com/Herrscherd/herrscher-transport">Transport</a>
</p>

<br>

Herrscher is a self-hosted daemon written in Go. It bridges a chat platform such as Discord or Telegram to AI coding agents: each slash command opens a session in its own git worktree, and every part of the system (the agent backend, the gateway, the memory) is a plugin you can swap.

### Core

- **[herrscher](https://github.com/Herrscherd/herrscher)**: the daemon and its TUI, in one binary
- **[herrscher-contracts](https://github.com/Herrscherd/herrscher-contracts)**: the shared ABI, NATS envelopes, gRPC services and plugin manifest
- **[herrscher-transport](https://github.com/Herrscherd/herrscher-transport)**: carries the ports over gRPC, with NATS for discovery

### Backends

- **[claude](https://github.com/Herrscherd/herrscher-claude-backend)**, **[codex](https://github.com/Herrscherd/herrscher-codex-backend)**, **[cursor](https://github.com/Herrscherd/herrscher-cursor-backend)**, **[grok](https://github.com/Herrscherd/herrscher-grok-backend)**, **[antigravity](https://github.com/Herrscherd/herrscher-antigravity-backend)**: one plugin per agent CLI
- **[pixellab](https://github.com/Herrscherd/herrscher-pixellab-backend)**: pixel art generation through PixelLab

### Gateways

- **[discord](https://github.com/Herrscherd/herrscher-discord-gateway)** and **[telegram](https://github.com/Herrscherd/herrscher-telegram-gateway)**

### Memory and policy

- **[orchestrator](https://github.com/Herrscherd/herrscher-orchestrator)**: the default conversation policy
- **[obsidian-memory](https://github.com/Herrscherd/herrscher-obsidian-memory)**: a markdown knowledge graph shared with you
- **[llm-extractor](https://github.com/Herrscherd/herrscher-llm-extractor)**: distills sessions into facts and skills
- **[jev-compactor](https://github.com/Herrscherd/herrscher-jev-compactor)**: prunes stale tool calls from the history
- **[github-forge](https://github.com/Herrscherd/herrscher-github-forge)**: GitHub on the Forge port
- **[superset-skills](https://github.com/Herrscherd/herrscher-superset-skills)**: playbooks for working with Superset

### Libraries

- **[dctl](https://github.com/Herrscherd/dctl)** and **[tgctl](https://github.com/Herrscherd/tgctl)**: dependency-free Discord and Telegram clients for Go

<sub>Built by <a href="https://vskstudio.fr">VSK Studio</a>.</sub>
