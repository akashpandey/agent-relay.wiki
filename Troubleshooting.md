# Troubleshooting

Common problems and how to fix them.

---

## Command not found

**Symptom:** Running `relay`, `codex-agent`, or any wrapper command says "command not found."

**Fix:**
- Check your PATH: `echo $PATH` — make sure it includes the directory where the commands are installed.
- If you installed via npm: run `npm bin -g` to find where global binaries are installed. Make sure that directory is on your PATH.
- If you installed from a Git checkout: make sure `~/.local/bin` is on your PATH and rerun `./install-skill`.
- Open a new terminal after changing PATH in `~/.bashrc` or `~/.zshrc`.
- Rerun `relay install` if links are missing.

---

## Provider login or authentication failure

**Symptom:** A wrapper fails with an authentication or login error.

**Fix:**
- Run the provider CLI directly (e.g., `codex`, `claude`, `opencode`, `agy`) and confirm it can answer a simple prompt.
- Check that the provider is on your PATH: `command -v codex`.
- If the provider binary is in a non-standard location, set the override variable (e.g., `AGENT_RELAY_CODEX_BIN=/path/to/codex`).
- Agent Relay does not manage provider credentials. Fix authentication with the provider's own setup process.

---

## SQLite startup failure

**Symptom:** The dashboard or MCP server fails to start with a SQLite error.

**Fix:**
- Check your Node.js version: `node --version`. Use Node.js 24 or newer. The declared minimum is 22.5.0, but SQLite support may not work correctly on older versions.

---

## Dashboard not accessible

**Symptom:** `http://localhost:4242` does not load.

**Fix:**
- Check if the dashboard is running:
  - Docker: `docker compose ps`
  - Foreground: check if the `agent-dashboard` terminal is still open.
- Check Docker logs: `docker compose logs --tail=50 agent-dashboard`
- Make sure port 4242 is not used by another process: `lsof -i :4242` or `ss -tlnp | grep 4242`.
- `relay dashboard` checks HTTP availability but does not start the dashboard.

---

## Task does not appear in the dashboard

**Symptom:** You ran a task but it is not visible in the dashboard.

**Fix:**
- Compare the log path printed in the wrapper's startup banner with the directory the dashboard is reading from.
- If you overrode `AGENT_RELAY_LOG_DIR` or `AGENT_RELAY_DATA_DIR`, make sure the same paths are used by all relay processes and the dashboard.
- For Docker, check that the host mount paths in `docker-compose.yml` match your log and data directories.

---

## Empty summary or verification

**Symptom:** A run shows no summary, no verification, and no changed files, even though the task completed.

**Fix:**
- The agent did not produce the expected JSON result contract at the end of its output.
- Inspect the raw log to see what the agent actually returned.
- This means the task's work is unverified. Review the changes manually.

---

## MCP tools not showing up

**Symptom:** Your AI assistant does not recognize `run_agent`, `get_run_result`, or other MCP tools.

**Fix:**
- Restart the AI tool (Claude Code, Codex, etc.) after MCP registration.
- Check the tool's MCP configuration file to confirm the `agent-relay` server is registered with the correct executable path.
- Run `relay mcp install` to re-register.
- Avoid registering the same MCP server through both a plugin and manual configuration.

---

## Docker permission or connection error

**Symptom:** Docker commands fail with permission errors.

**Fix:**
- Run `docker info` and fix any errors it reports.
- On WSL2, check that Docker Desktop's WSL integration is enabled for your distribution.
- Make sure your user is in the `docker` group, or use `sudo` for Docker commands.

---

## Session details or costs are missing

**Symptom:** The dashboard shows a run but token counts and cost estimates are blank.

**Fix:**
- Check that provider data mounts are configured in `docker-compose.yml` (e.g., `- ${HOME}/.codex:/codex_data:ro`).
- Not every provider records every metric. Some providers do not expose token counts or cost data.

---

## Running `relay doctor`

`relay doctor` checks your environment and reports problems:

```bash
relay doctor
```

It verifies: installed tools, PATH, Docker status, dashboard availability, configuration files, and MCP registration. Start here if you are not sure what is wrong.
