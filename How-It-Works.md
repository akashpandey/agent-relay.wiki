# How It Works

This page explains the components of Agent Relay and what happens when a task is delegated.

---

## Components

Agent Relay has four parts:

1. **The `relay` CLI** — The main command-line tool. Launches tasks, looks up results, manages workspaces, and handles relay takeover.

2. **Provider wrappers** (`claude-agent`, `codex-agent`, `opencode-agent`, `antigravity-agent`) — Shell scripts that run each AI tool non-interactively. They normalize the different CLI syntaxes into a consistent interface: take a task as an argument, run in the current directory, log output, and return a structured result.

3. **The MCP server** (`agent-relay-mcp`) — A local stdio MCP (Model Context Protocol) server that exposes Agent Relay as typed tools. AI assistants that support MCP can call tools like `run_agent`, `get_run_result`, and `wait_for_run` directly, without needing shell commands.

4. **The dashboard** — A local web interface at `http://localhost:4242`. Displays run history, live log streaming, token usage, changed files, and structured results. Backed by a local SQLite database (`data/subagents.db`).

---

## What happens when a task runs

When you (or your AI assistant) run a task like `relay codex "Add tests for the parser"`:

1. The `relay` CLI identifies the target provider (`codex`) and invokes the `codex-agent` wrapper.

2. The wrapper:
   - Prints a startup banner with the run log path.
   - Runs the provider CLI non-interactively (e.g., `codex exec`) in the current directory.
   - Injects a system prompt that asks the agent to end with a structured JSON result.
   - Logs all output (stdout and stderr) to a timestamped file under `~/agent-relay/logs/`.
   - Preserves the real exit code.

3. The agent does its work — reading files, editing code, running tests, etc.

4. When the agent finishes, it outputs a JSON result contract:

```json
{
  "outcome": "done",
  "summary": "Added parser tests and verified the test suite.",
  "changedFiles": ["tests/parser.test.js"],
  "verification": [
    { "command": "npm test", "status": "passed", "reason": "" }
  ],
  "blockers": [],
  "incomplete": [],
  "nextSteps": []
}
```

5. Agent Relay parses this result, stores it in the SQLite database, and makes it available through `relay result`, the MCP tools, and the dashboard.

---

## The result contract

Every wrapper asks the agent to end its final response with a JSON object. This is how Agent Relay knows whether the task actually succeeded, rather than relying on exit codes.

| Field | Meaning |
|---|---|
| `outcome` | `done` (task completed), `partial` (some work done, some left), `blocked` (cannot proceed), or `failed` (error). |
| `summary` | Plain-text description of what was done. |
| `changedFiles` | List of files the agent modified. |
| `verification` | Commands the agent ran to verify its work, with pass/fail status. |
| `blockers` | Problems that prevented completion. |
| `incomplete` | Work items the agent did not finish. |
| `nextSteps` | Suggested follow-up tasks. |

A task is marked `accepted: true` only when `outcome` is `done` and no attention flags were raised. Everything else requires human review.

---

## Architecture diagram

```
Developer / AI Coding Session
         |
         v
  +-----------------+
  |  Supported AI   |
  |   Harnesses     |
  | (Claude Code,   |
  |  Codex, OpenCode|
  |  Antigravity)   |
  +--------+--------+
           |
     MCP tools or shell commands
           |
           v
  +-----------------+
  | agent-relay     |
  | (relay CLI,     |
  |  MCP server,    |
  |  takeover)      |
  +--------+--------+
           |
           v
  +-----------------+
  | Wrappers        |
  | (claude-agent,  |
  |  codex-agent,   |
  |  opencode-agent,|
  |  antigravity-   |
  |  agent)         |
  +--------+--------+
           |
           v
  +-----------------+
  | Storage         |
  | (SQLite DB,     |
  |  run logs,      |
  |  dashboard)     |
  +-----------------+
```

The wrappers run the provider CLIs. The results and logs go into local storage. The dashboard reads from that storage. No data leaves your machine through Agent Relay itself (though the provider CLIs do send prompts and code to their own cloud services).
