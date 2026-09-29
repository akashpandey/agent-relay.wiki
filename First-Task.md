# First Task

This page walks through running your first delegated task and checking the result.

Before starting, make sure you have completed [[Installation]].

---

## Option A: Ask your AI assistant (the normal way)

Open your usual AI coding tool (Claude Code, Codex, etc.) and type a prompt like:

> Use agent-relay to have Codex describe this repository in one sentence. Do not edit any files.

Replace "Codex" with whichever tool you have installed. Your assistant delegates the task through Agent Relay, waits for the result, and reports back in your chat.

This is the intended way to use Agent Relay. You do not need to open another terminal.

---

## Option B: Run from the terminal directly

If you want to see what happens under the hood, or you prefer scripting:

```bash
cd /path/to/your/repository
relay codex "Describe this repository in one sentence. Do not edit files or run commands that modify it."
```

Replace `codex` with your authenticated provider (`claude`, `codex`, `opencode`, or `antigravity`).

The wrapper prints a startup banner with the log file path, runs the AI tool non-interactively, and prints the result when done.

---

## Checking the result

After a run completes, check its structured result:

```bash
relay result --last
```

The result includes:

- **outcome** — `done`, `partial`, `blocked`, or `failed`.
- **summary** — What the agent did.
- **changedFiles** — Files that were modified (if any).
- **verification** — Commands the agent ran and whether they passed.
- **blockers** — Problems that prevented completion.
- **incomplete** — Work items the agent did not finish.

A zero exit code from the wrapper only means the process ran. It does not mean the task succeeded. Always check the structured result.

---

## Checking the dashboard

If the dashboard is running, open `http://localhost:4242` in your browser. Your task should appear in the list with the correct provider and workspace name.

Click on the task to open its detail view, which shows:

- Live or completed log output.
- Token usage and estimated cost.
- Changed files and diffs.
- Tool calls the agent made (shell commands, file edits, searches).
- Buttons to copy the CLI command, rerun the task, or hand it off to another provider.

An empty dashboard before your first run is normal.

---

## What does "accepted" mean?

Agent Relay enforces an acceptance contract. A task is only marked `accepted: true` when:

- The agent reported `outcome: done`.
- No attention flags were raised.

If you are automating tasks, check the `accepted` field from `relay result` or the MCP `get_run_result` tool. Do not rely on process exit codes alone.
