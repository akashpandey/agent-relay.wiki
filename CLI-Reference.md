# CLI Reference

All commands provided by Agent Relay.

---

## The `relay` command

`relay` (also available as `agent-relay` or `agent`) is the main entry point.

### Running a task

```bash
relay <provider> "task description"
relay <workspace> <provider> "task description"
```

`provider` is one of: `codex`, `claude`, `opencode`, `antigravity`.

`workspace` is an optional alias configured with `relay init`. If omitted, the current directory is used.

Examples:
```bash
relay codex "Fix the failing parser test. Run the test suite and report the result."
relay claude "Review the current git diff for regressions. Do not edit files."
relay my-app opencode "Add input validation to the login endpoint."
```

### Looking up results

```bash
relay result --last              # Show the most recent run's result
relay result <workspace>         # Show the latest result for a workspace
```

### Continuing a previous run

```bash
relay continue <workspace> "Follow-up task"
relay continue <workspace> --to codex "Continue using a different provider"
```

Continuation requires a recorded provider session ID from the previous run.

### Relay takeover

```bash
relay takeover codex                       # Take over in current workspace
relay takeover <workspace> opencode        # Take over a named workspace
relay takeover <workspace> claude "Finish the remaining tests"
```

See [[Relay Takeover]] for details.

### Workspace management

```bash
relay init                # Scan ~/Code for git repos and create workspace aliases
relay workspaces          # List configured workspaces
```

The scan root can be changed with `AGENT_RELAY_CODE_ROOT="/path/to/repos" relay init`. Workspace config is stored at `~/.config/agent-relay/workspaces.json`.

### Task routing

```bash
relay route <route-name> "task"
relay route <workspace> <route-name> "task"
```

See [[Task Routing]] for details.

### Dashboard and diagnostics

```bash
relay dashboard            # Check if the dashboard is reachable at localhost:4242
relay dashboard restart    # Restart the dashboard service
relay doctor               # Check environment, tools, and configuration
relay models               # List available models across all providers
relay models <provider>    # List models for a specific provider
```

### Maintenance

```bash
relay prune --dry-run --older-than 30d    # Preview log cleanup
relay prune --older-than 30d              # Actually remove old logs
```

### MCP registration

```bash
relay install              # Full setup (skills, MCP, dashboard)
relay mcp install          # Register MCP server only
```

---

## Provider wrappers

Each wrapper runs its AI tool non-interactively. They accept a task as a command-line argument or from stdin.

### Common usage

```bash
<wrapper> "task description"
printf '%s\n' "task description" | <wrapper>
<wrapper> --help
<wrapper> --models
```

### `opencode-agent`

Runs `opencode run --dir "$PWD" --auto`.

```bash
opencode-agent "Fix the bug in src/parser.ts"
OPENCODE_MODEL='openai/gpt-5.6-sol' opencode-agent "Add tests for the API"
```

### `opencode-agent-fallback`

Probes a chain of models and uses the first one that is not rate-limited.

```bash
OPENCODE_MODEL_CHAIN='opencode-go/glm-5.2,zai-coding-plan/glm-5.2' \
  opencode-agent-fallback "Build the UI described in TASK.md"
```

### `claude-agent`

Runs `claude --print`.

```bash
claude-agent "Review this repo for security issues"
CLAUDE_MODEL='opus' claude-agent "Deep analysis of the auth module"
```

### `codex-agent`

Runs `codex exec`.

```bash
codex-agent "Add input validation and run tests"
CODEX_MODEL='latest' codex-agent "Refactor the database layer"
```

### `antigravity-agent`

Runs `agy --print`.

```bash
antigravity-agent "Review the current git diff"
AGY_MODEL='gemini-3.8-flash-high' antigravity-agent "Audit dependencies"
```

---

## Other commands

| Command | Purpose |
|---|---|
| `agent-relay-mcp` | Start the MCP server (stdio mode). Normally launched automatically by the harness. |
| `agent-dashboard` | Run the dashboard web server in the foreground. |
| `agent-doctor` | Check Docker, the dashboard container, and the post-commit hook. |
| `agent-wait` | Wait for one or more runs to complete and report acceptance. Exits nonzero if any result has `accepted: false`. |
| `install-skill` | Link commands and skills from a Git checkout (used instead of npm install). |

---

## MCP tools

When registered with an AI tool, the MCP server provides these tools:

| Tool | Purpose |
|---|---|
| `run_agent` | Launch a task with a specific provider and prompt. |
| `list_workspaces` | List configured workspace aliases. |
| `list_runs` | List recent runs, with optional search (`q`, `since`, `until`). |
| `get_run_result` | Get the structured result of a completed run. |
| `wait_for_run` | Block until a run completes and return its result. |
| `get_session_history` | Inspect conversation turns from prior sessions. |
| `get_log_tail` | Read the tail of a run's log file. |
| `search_log` | Search within a run's log file. |
| `continue_run` | Continue a previous run with a follow-up prompt. |
| `takeover_run` | Hand off a run to a different provider. |
| `doctor` | Run environment diagnostics. |
| `list_models` | List available models. |
| `kill_run` | Terminate a running process. |
