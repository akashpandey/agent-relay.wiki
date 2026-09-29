# Installation

This page covers how to install Agent Relay on your machine.

---

## What you need before installing

- **Linux**, or Linux inside WSL2 on Windows. Native Windows and macOS are not tested. The wrappers use Linux utilities (`setsid`, `timeout`, `/proc`).
- **Node.js** version 22.5.0 or newer. Version 24+ is recommended and is what the project's CI uses.
- **Git**.
- **At least one AI coding tool** installed and authenticated on your machine:
  - [Claude Code](https://code.claude.com/docs/en/setup) (the `claude` command)
  - [Codex CLI](https://github.com/openai/codex) (the `codex` command)
  - [OpenCode](https://opencode.ai/docs/) (the `opencode` command)
  - [Antigravity CLI](https://antigravity.google/docs/cli/) (the `agy` command)

You do not need all four. One is enough.

Agent Relay does not install, manage, or provide credentials for any of these tools. It assumes they are already working. Open the tool directly and confirm it can answer a prompt before proceeding.

**Optional:** [Docker](https://docs.docker.com/engine/install/) and [Docker Compose](https://docs.docker.com/compose/install/linux/) if you want the dashboard to run as a persistent background container. You can also run the dashboard without Docker.

### Check readiness

Run these to confirm your prerequisites (replace `codex` with whichever tool you have):

```bash
node --version          # Should print v22.5.0 or newer
git --version
command -v codex        # Should print a path
```

If you want Docker for the dashboard:
```bash
docker info
docker compose version
```

---

## Install from npm (recommended)

```bash
npm install -g @akashpandey/agent-relay
relay install
```

**Important:** The package name is `@akashpandey/agent-relay` (scoped). The unscoped name `agent-relay` on npm belongs to a different, unrelated project.

### What `relay install` does

`relay install` detects your environment and configures everything:

1. Finds which AI tools (`claude`, `codex`, `opencode`, `agy`) are on your PATH.
2. Links the shared `agent-relay` skill into each detected tool's skill directory.
3. Registers the `agent-relay` MCP server with each detected tool.
4. Optionally adds a Claude Code SessionStart reminder hook.
5. Optionally starts the local dashboard at `http://localhost:4242`.

Example output:
```
claude: skill+bin ok, mcp registered
codex: skill+bin ok, mcp registered
opencode: not found on PATH, skipped
agy: not found on PATH, skipped
```

You can also run the interactive terminal setup wizard instead:
```bash
relay install --tui
```

---

## Install from a Git checkout

Use this if you want to track the `main` branch or contribute:

```bash
git clone https://github.com/akashpandey/agent-relay.git "$HOME/agent-relay"
cd "$HOME/agent-relay"
./install-skill
export PATH="$HOME/.local/bin:$PATH"
```

Add the `export PATH` line to your `~/.bashrc` or `~/.zshrc` so it persists. Open a new terminal and confirm `command -v relay` prints a path. No `sudo` or `npm install` is needed for a Git checkout.

Keep the checkout directory. Commands and skills are symlinks into it.

---

## Setting up the dashboard

The dashboard is a local web interface at `http://localhost:4242` that shows your agent runs, their logs, token usage, changed files, and results.

### Option 1: Let `relay install` handle it

`relay install` offers to start the dashboard for you. This is the simplest path.

### Option 2: Docker (persistent, survives terminal close)

```bash
cd "$HOME/agent-relay"   # or wherever you installed it
cp docker-compose.sample.yml docker-compose.yml
mkdir -p data logs
docker compose up -d --build
```

Edit `docker-compose.yml` to set the port mapping to `"127.0.0.1:4242:4242"` for local-only access. The dashboard has no login; keep it local.

Check it is running:
```bash
docker compose ps
relay dashboard
```

Open `http://localhost:4242` in your browser.

### Option 3: Foreground Node process (no Docker)

```bash
HOST=127.0.0.1 agent-dashboard
```

This runs in the foreground and stops when you close the terminal or press Ctrl+C. Run the command again to restart.

Do not run both Docker and the foreground process on the same port.

---

## Verifying the installation

```bash
relay doctor
```

This checks your environment, installed tools, and configuration.

---

## Updating

From an npm install:
```bash
npm install -g @akashpandey/agent-relay@latest
relay install
```

Then restart the dashboard and any open AI tool sessions.

From a Git checkout:
```bash
cd "$HOME/agent-relay"
git pull --ff-only
./install-skill
```

If using Docker, also rebuild and recreate the dashboard container:
```bash
docker compose build agent-dashboard
docker compose up -d --no-build --force-recreate agent-dashboard
```

---

## Uninstalling

1. Stop active tasks and the dashboard (`docker compose down` or Ctrl+C).
2. Remove symlinks in `~/.local/bin` that point into the checkout.
3. Remove skill links that the installer created.
4. Remove relay MCP entries from your AI tools' configuration.
5. Restart your AI tools.
6. Save any logs or data you want to keep, then delete the checkout directory.

For an npm install, run `npm uninstall -g @akashpandey/agent-relay` instead of steps 2-3.
