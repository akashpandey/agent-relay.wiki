# Dashboard

The Agent Relay dashboard is a local web interface for monitoring agent runs.

---

## Accessing the dashboard

URL: `http://localhost:4242`

The dashboard runs on your machine. It has no login, no authentication, and no cloud component. Keep it bound to `127.0.0.1` if you do not want it accessible from other machines on your network.

---

## What the dashboard shows

### Run list

The main page shows a table of all agent runs with:

- Provider name (Claude, Codex, OpenCode, Antigravity).
- Task prompt (first line).
- Status (running, completed, failed).
- Outcome (done, partial, blocked, unknown).
- Workspace name.
- Model used.
- Token count or file size.
- Duration.
- Start time.

You can filter by provider, status, outcome, and workspace. Runs that need attention (failed, blocked, or flagged) are highlighted.

### Run detail modal

Clicking a run opens a detail view with:

- **Live terminal** — Streaming log output for running tasks, or the full log for completed ones.
- **Tools tab** — Every tool call the agent made: shell commands, file edits, file reads, and grep searches. Each entry shows the tool name, a detail snippet, and a copy button.
- **Markdown tab** — The agent's structured summary, if one was recorded.
- **Diffs tab** — Changed files with their diffs, if available.
- **Left sidebar** — The original task prompt, token breakdown (input, output, reasoning, cache), estimated cost, and a list of modified files.
- **Header buttons:**
  - Copy CLI — Copies the command to reproduce this run.
  - Continue — Copies a command to continue this run in the same session.
  - Run Again — Copies a command to rerun the same task.
  - Copy Prompt — Copies the original task prompt.
  - Copy Log — Copies the visible log content.
  - Raw Log — Downloads the raw log file.
  - Stop Process — Sends a kill signal to a running task.
  - Relay Takeover — Shows copy-to-clipboard commands for handing the session to another provider.

---

## Starting the dashboard

See [[Installation]] for setup options. In short:

- `relay install` offers to start it during setup.
- Docker: `docker compose up -d --build` for a persistent background service.
- Foreground: `HOST=127.0.0.1 agent-dashboard` (stops when you close the terminal).

Check availability:
```bash
relay dashboard
```

This checks whether the dashboard responds at `http://localhost:4242`. It does not start the dashboard.

Restart:
```bash
relay dashboard restart
```

---

## Data storage

- **SQLite database** — `data/subagents.db`. Contains run metadata, token counts, costs, results, tool calls, and diffs. Persists even if raw log files are deleted.
- **Log files** — `~/agent-relay/logs/` (or the path set by `AGENT_RELAY_LOG_DIR`). Raw terminal output from each run. Not rotated automatically. Clean up periodically with `rm -rf ~/agent-relay/logs/*` or `relay prune`.

The dashboard reads from both. Full log download and search require the log file to still exist. Run metadata and results remain available from the database regardless.
