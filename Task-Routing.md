# Task Routing

Task routing lets you automatically choose a provider and model based on the task type, without hardcoding model preferences into your project's `AGENTS.md` or `CLAUDE.md` files.

---

## Creating a routing config

Generate a starter config for a repository:

```bash
cd /path/to/repo
relay config init
```

Or create a personal global config (used when no repository config exists):

```bash
relay config init --global
```

Both commands generate a config file with examples and the model names they discovered on your system. They will not overwrite an existing config. `relay install` also creates the global sample if one does not already exist.

---

## Config format

The config file uses JSON with optional comments (JSONC). Example:

```jsonc
{
  "routing": {
    "ui": {
      "provider": "opencode",
      "model": "glm/latest",
      "keywords": ["ui", "layout", "component"],
      "patterns": ["src/components/**", "*.css"]
    },
    "backend": {
      "provider": "codex",
      "model": "latest",
      "keywords": ["api", "database", "migration"],
      "patterns": ["server/**", "migrations/**"]
    }
  },
  "default": { "provider": "codex" }
}
```

These are examples. Set `provider` to one of `opencode`, `codex`, `claude`, or `antigravity`. Set `model` to a selector accepted by that provider's wrapper.

The `available_models_on_host` field in generated configs is informational only. It does not select a model. Do not put credentials in this file.

---

## How routing works

Rules are checked in file order. The first match wins.

1. If the task prompt contains a keyword from a route's `keywords` list, that route matches.
2. If a `targetPath` is supplied by the caller, it is checked against the route's `patterns` globs.
3. If no route matches, the `default` provider is used.

An explicit `provider` argument bypasses routing entirely. An explicit `model` argument overrides the route's model.

---

## Using routes

From the terminal:

```bash
relay route ui "Update the settings layout"
relay route my-repo backend "Fix the API endpoint"
```

From MCP, pass `route: "ui"` in the `run_agent` arguments.

---

## Config file locations

Relay searches for the config in this order:

1. The target workspace directory and its parent directories, looking for `.agent-relay.json`, `.agent-relay.jsonc`, or `agent-relay.json`.
2. The global config at `~/.config/agent-relay/routing.json` (changeable with `AGENT_RELAY_ROUTING_CONFIG`).

The nearest repository config replaces the global config. They are not merged.

A missing named route or invalid config will cause the launch to fail, rather than silently picking a different model.

Routing only applies to `relay route` and MCP `run_agent`. Direct provider commands (like `codex-agent "task"`) do not use routing.
