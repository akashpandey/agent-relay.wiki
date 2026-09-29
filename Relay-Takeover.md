# Relay Takeover

Relay Takeover lets you hand off an in-progress task from one AI tool to another. This is useful when a provider hits a rate limit, runs out of tokens, or when you want a different model to finish the work.

---

## How it works

When you run `relay takeover`, Agent Relay:

1. Inspects local session logs from the previous harness.
2. Extracts the original user goal.
3. Lists files the previous agent touched or inspected.
4. Captures the last assistant message, including any exhaustion or error signals.
5. Runs `git status -s` and `git diff --stat` to capture the current workspace state.
6. Packages all of this into a structured prompt for the target provider.

The receiving agent gets enough context to understand what was already done and what remains. It does not receive the original agent's internal state or full conversation history — it gets a summary of the available local context and the current state of the repository.

---

## Commands

### Take over the current workspace

```bash
relay takeover codex
```

This inspects the current directory's session history and hands off to Codex.

### Take over a named workspace

```bash
relay takeover my-app opencode
```

### Take over with an explicit instruction

```bash
relay takeover my-app claude "Finish the remaining unit tests and report verification"
```

### Continue a previous run but switch providers

```bash
relay continue my-app --to codex "Continue where the last run stopped"
```

---

## What gets passed to the new provider

| Information | Source |
|---|---|
| Original user goal | Extracted from the previous session logs. |
| Files touched or inspected | Working file list from the prior session. |
| Previous harness status | Last assistant message, including any rate limit or token limit signals. |
| Git workspace state | Uncommitted changes from `git status` and `git diff`. |
| Target directive | Your instruction for the new provider, if you provided one. |

---

## From the dashboard

When you open a run in the dashboard, the left sidebar shows a "Relay Takeover" card (if the run has session context). It provides one-click copy buttons for takeover commands to each alternate provider.

---

## Things to know

- Takeover is a context summary, not a state transfer. The receiving agent still needs to verify assumptions about the codebase.
- The new provider starts a fresh session with the assembled context. It does not have access to the original provider's internal memory or conversation.
- Provider charges apply for the new session.
