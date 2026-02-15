# hive-mcp Wiki

**Your AI finally remembers.** Persistent, project-scoped memory for Claude with semantic search, multi-agent swarm orchestration, and full Emacs integration.

## Quick Links

| Guide | Description |
|-------|-------------|
| [[Ecosystem]] | Architecture, open source strategy, contributing |
| [[Interfaces-and-Protocols]] | **NEW:** All ~49 Clojure protocols with method signatures |
| [[Installation]] | Step-by-step setup for new users |
| [[Infrastructure-Setup]] | Docker, Ollama, OpenRouter, Chroma |
| [[Emacs-Configuration]] | Doom Emacs and vanilla Emacs configs |
| [[Tools-Reference]] | Most-used MCP tools quick reference |
| [[Presets]] | System prompts for ling/drone specialization |
| [[Session-Continuity]] | /wrap and /catchup for session memory |
| [[Kanban]] | In-memory task tracking for agent sessions |
| [[Seed-Memories]] | Bootstrap projects with pre-built knowledge |
| [[Troubleshooting]] | Common issues and solutions |

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                         Claude                              │
│                           │                                 │
│                     MCP Protocol                            │
│                           │                                 │
├───────────────────────────┼─────────────────────────────────┤
│                           ▼                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              hive-mcp (Clojure)                      │   │
│  │                                                      │   │
│  │  Memory ──► Chroma (semantic) + JSON (fallback)     │   │
│  │  Channel ──► WebSocket:9999 (push events)           │   │
│  │  Swarm ──► Parallel Claude/Ollama/OpenRouter        │   │
│  │  Hivemind ──► Agent coordination                    │   │
│  └─────────────────────────────────────────────────────┘   │
│                           │                                 │
│                     emacsclient                             │
│                           │                                 │
│                           ▼                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                 Emacs (daemon)                       │   │
│  │                                                      │   │
│  │  hive-mcp.el ──► Memory, Context, Workflows         │   │
│  │  Addons ──► Magit, CIDER, Projectile, Org...        │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## Key Features

- **Persistent Memory**: Notes, conventions, decisions, snippets stored locally
- **Semantic Search**: Find by meaning using Ollama embeddings + Chroma
- **Session Continuity**: `/wrap` saves context, `/catchup` restores it
- **Multi-Agent Swarm**: Spawn parallel workers (Claude, Ollama, OpenRouter)
- **172 MCP Tools**: Full Emacs control - buffers, git, projects, REPL

## Getting Started

1. **[[Installation]]** - Clone repos, install dependencies
2. **[[Infrastructure-Setup]]** - Start Docker services, configure LLM backends
3. **[[Emacs-Configuration]]** - Load elisp modules
4. **Register MCP** - `claude mcp add emacs -- ./start-bb-mcp.sh`
5. **Verify** - `claude` then test with `emacs_status`

## Ecosystem Repositories

| Repository | License | Description |
|------------|---------|-------------|
| [hive-mcp](https://github.com/hive-agi/hive-mcp) | AGPL-3.0 | Core engine - memory, swarm, MCP tools |
| [olympus-web-ui](https://github.com/hive-agi/olympus-web-ui) | MIT | Web dashboard for swarm monitoring |
| [hive-connectors](https://github.com/hive-agi/hive-connectors) | MIT | GitHub, Slack, Linear integrations |
| [bb-mcp](https://github.com/hive-agi/bb-mcp) | MIT | Lightweight Babashka MCP wrapper |
| [clojure-mcp](https://github.com/hive-agi/clojure-mcp) | MIT | Standalone Clojure MCP tools |

See [[Ecosystem]] for full architecture and open source strategy.
