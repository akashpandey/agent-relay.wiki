# Environment Variables

Every environment variable accepted by Agent Relay's wrappers.

---

## Common to all wrappers

| Variable | Default | Description |
|---|---|---|
| `AGENT_RELAY_LOG_DIR` | `~/agent-relay/logs` | Directory where run log files are written. |
| `AGENT_RELAY_SESSION` | *(none)* | Provider session/conversation ID to resume a previous run. |

---

## `opencode-agent`

| Variable | Default | Description |
|---|---|---|
| `OPENCODE_MODEL` | *(provider default)* | Model in `provider/model` format (e.g., `openai/gpt-5.6-sol`). |
| `OPENCODE_VARIANT` | *(none)* | Optional model variant. |
| `OPENCODE_AGENT` | *(none)* | Optional agent name. |
| `OPENCODE_TIMEOUT` | `7200` | Timeout in seconds. |
| `OPENCODE_LOGS` | *(enabled)* | Set to `0` to suppress the wrapper's startup log banner. |

---

## `opencode-agent-fallback`

| Variable | Default | Description |
|---|---|---|
| `OPENCODE_MODEL_CHAIN` | *(required)* | Comma-separated list of `provider/model` names in priority order. |
| `OPENCODE_PROBE_TIMEOUT` | `30` | Seconds for the probe call to each candidate model. |
| `OPENCODE_TIMEOUT` | `7200` | Seconds for the real task once a model is selected. |
| `OPENCODE_VARIANT` | *(none)* | Passed through to `opencode-agent`. |
| `OPENCODE_AGENT` | *(none)* | Passed through to `opencode-agent`. |
| `OPENCODE_LOGS` | *(enabled)* | Passed through to `opencode-agent`. |

---

## `antigravity-agent`

| Variable | Default | Description |
|---|---|---|
| `AGY_MODEL` | *(provider default)* | Model label as shown by `agy models`. |
| `AGY_PRINT_TIMEOUT` | `120m` | Timeout for print mode. |
| `AGY_LOG_FILE` | *(none)* | Path for `agy`'s own internal log (separate from the wrapper's run log). |
| `AGY_LOGS` | *(enabled)* | Set to `0` to suppress the wrapper's startup log banner. |

---

## `claude-agent`

| Variable | Default | Description |
|---|---|---|
| `CLAUDE_MODEL` | *(provider default)* | Claude Code model alias or full model ID (e.g., `opus`, `sonnet`). |
| `CLAUDE_FALLBACK_MODEL` | *(none)* | Comma-separated fallback model aliases or IDs. |
| `CLAUDE_EFFORT` | *(none)* | Reasoning effort: `low`, `medium`, `high`, `xhigh`, or `max`. |
| `CLAUDE_TIMEOUT` | `7200` | Timeout in seconds. |
| `CLAUDE_LOGS` | *(enabled)* | Set to `0` to suppress the wrapper's startup log banner. |

---

## `codex-agent`

| Variable | Default | Description |
|---|---|---|
| `CODEX_MODEL` | *(provider default)* | Codex model selector (e.g., `latest`, `terra`, `luna`). |
| `CODEX_EFFORT` | *(none)* | Reasoning effort: `low`, `medium`, `high`, `xhigh`, `max`, or `ultra`. |
| `CODEX_SANDBOX` | `workspace-write` | Sandbox mode. Falls back to `danger-full-access` if the host blocks Bubblewrap user namespaces. |
| `CODEX_TIMEOUT` | `7200` | Timeout in seconds. |
| `CODEX_LOGS` | *(enabled)* | Set to `0` to suppress the wrapper's startup log banner. |

---

## Path overrides

If a provider CLI is not on your PATH, override its location:

| Variable | Description |
|---|---|
| `AGENT_RELAY_CLAUDE_BIN` | Absolute path to the `claude` executable. |
| `AGENT_RELAY_CODEX_BIN` | Absolute path to the `codex` executable. |
| `AGENT_RELAY_OPENCODE_BIN` | Absolute path to the `opencode` executable. |
| `AGENT_RELAY_AGY_BIN` | Absolute path to the `agy` executable. |

---

## Configuration paths

| Variable | Default | Description |
|---|---|---|
| `AGENT_RELAY_CODE_ROOT` | `~/Code` | Default directory scanned by `relay init` for git repositories. |
| `AGENT_RELAY_WORKSPACES_CONFIG` | `~/.config/agent-relay/workspaces.json` | Path to workspace aliases config. |
| `AGENT_RELAY_ROUTING_CONFIG` | `~/.config/agent-relay/routing.json` | Path to the global routing config. |
| `AGENT_RELAY_DATA_DIR` | `data/` (relative to install) | Directory for the SQLite database. |
