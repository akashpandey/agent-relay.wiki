# Agent Relay Wiki

Agent Relay connects the local AI coding assistants you already use — Claude Code, Codex CLI, Antigravity (AGY), and OpenCode — so they can delegate tasks to each other without you switching terminals.

You stay in one terminal tab talking to one AI assistant. When a task needs a different model or a second opinion, your assistant delegates through Agent Relay and reports back with a verified result.

Everything runs locally. Run data is stored in a local SQLite database. There is no cloud service, no telemetry, and no account to create.

---

## Pages

- **[[Installation]]** — How to install Agent Relay and set up the dashboard.
- **[[First Task]]** — Running your first delegated task and checking the result.
- **[[How It Works]]** — What happens when your assistant delegates a task.
- **[[CLI Reference]]** — All commands and their options.
- **[[Environment Variables]]** — Every environment variable the wrappers accept.
- **[[Dashboard]]** — The local web dashboard at `http://localhost:4242`.
- **[[Relay Takeover]]** — Handing off a task to a different AI tool when one runs out of tokens.
- **[[Task Routing]]** — Choosing a provider and model automatically based on the task.
- **[[Troubleshooting]]** — Common problems and how to fix them.

---

## Supported AI tools

Agent Relay works with any combination of these CLI tools:

| Tool | CLI command | Wrapper command |
|---|---|---|
| Claude Code (Anthropic) | `claude` | `claude-agent` |
| Codex CLI (OpenAI) | `codex` | `codex-agent` |
| Antigravity CLI (Google) | `agy` | `antigravity-agent` |
| OpenCode | `opencode` | `opencode-agent` |

You need at least one of these installed and authenticated. You do not need all four.

---

## Quick links

- [GitHub repository](https://github.com/akashpandey/agent-relay)
- [npm package](https://www.npmjs.com/package/@akashpandey/agent-relay)
- [Changelog](https://github.com/akashpandey/agent-relay/blob/main/CHANGELOG.md)
- [License (MIT)](https://github.com/akashpandey/agent-relay/blob/main/LICENSE)
