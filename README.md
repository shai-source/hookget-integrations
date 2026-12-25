# HookGet integrations

[HookGet](https://hookget.com) is one event pipeline for webhooks, dashboards and monitoring. Publish an
event once; HookGet signs it, delivers it to your HTTPS endpoints, retries it, keeps what cannot be delivered
in a dead-letter queue and records every attempt. It also ingests events from 29 sources and draws dashboards
from them. This repository holds the connection files for AI assistants and MCP directories: config only, no
server code.

Connect an assistant to HookGet and it can wire up sources and endpoints, explain why a delivery failed,
build dashboards from your data and set up job monitoring. You approve the connection in your HookGet
dashboard. No API key to copy.

**Server address (Streamable HTTP, OAuth 2.1 with PKCE):**

```
https://api.hookget.com/mcp
```

Dynamic client registration is supported. Without a token the server answers `401` with a `WWW-Authenticate`
header, so clients start the sign-in by themselves. You need a HookGet account; an owner or admin approves the
connection. The connection gets the approver's permissions without the right to manage keys or members, lasts
90 days, and is listed and revocable on the Keys page. Clients that cannot sign in with OAuth can send an API
key as a bearer token instead (see Claude Code below).

## Connect in a minute

### Claude (claude.ai and the apps)

Settings, Connectors, Add custom connector. Paste the address, press Connect, sign in to HookGet and approve.

### Claude Code

```bash
claude mcp add --transport http hookget https://api.hookget.com/mcp
```

Then type `/mcp`, choose hookget and sign in. To use a key instead (an `hg_test_` key keeps the assistant on
the test project):

```bash
claude mcp add --transport http hookget https://api.hookget.com/mcp --header "Authorization: Bearer hg_test_..."
```

Or install the plugin from this repository (it also adds two short skills: guided setup, and operating HookGet safely):

```bash
claude plugin marketplace add shai-source/hookget-integrations
claude plugin install hookget@hookget
```

### ChatGPT

Add a custom connector (Developer mode) with the address above and OAuth as the sign-in method. The exact
menu names change often; see [hookget.com/mcp](https://hookget.com/mcp/).

### Codex (CLI and IDE)

```bash
codex mcp add hookget --url https://api.hookget.com/mcp
codex mcp login hookget
```

Or put this in `~/.codex/config.toml`:

```toml
[mcp_servers.hookget]
url = "https://api.hookget.com/mcp"
```

then run `codex mcp login hookget` (add `--no-browser` on a machine without a browser). Codex also reads
plugin marketplaces; this repository has one:

```bash
codex plugin marketplace add shai-source/hookget-integrations
```

The plugin lives in [`plugins/hookget`](plugins/hookget) (`.codex-plugin/plugin.json` and `.mcp.json`).

### Gemini CLI

```bash
gemini extensions install https://github.com/shai-source/hookget-integrations
```

Then start Gemini CLI and run `/mcp auth hookget`. Or add it by hand to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "hookget": { "httpUrl": "https://api.hookget.com/mcp" }
  }
}
```

### Cursor

`~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "hookget": { "url": "https://api.hookget.com/mcp" }
  }
}
```

Open Settings, MCP, and sign in next to hookget.

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "hookget": { "type": "http", "url": "https://api.hookget.com/mcp" }
  }
}
```

Start the server from the file, sign in when VS Code asks.

## The 67 tools

| Area | Tools | What for |
|---|---|---|
| Events and delivery | 9 | Publish events, read the delivery timeline, replay, dead-letter queue, statistics, event types |
| Endpoints | 11 | Create, pause, resume, test, recover, rotate a signing secret, health, diagnose a failing destination |
| Sources | 7 | See the 29 connectors, connect one, check its health, resync |
| Data and dashboards | 10 | Describe the data, suggest and compose dashboards, create, update, read, delete |
| Alerts | 4 | Alert channels: list, set, test, delete |
| Monitoring | 6 | Heartbeats for scheduled jobs and uptime checks for URLs |
| Industry packs | 4 | Ready-made dashboards for an industry, with removable sample data |
| TV screens | 3 | List, update and unpair dashboard screens |
| Private Repo | 9 | Health and checkpoint history for protected repositories, without code or paths |
| AI spend | 3 | Spend by model, tag or person, and remaining gateway credits |
| Support | 1 | Report a bug |

Of these, 30 only read and 11 are destructive (deletes, secret rotation, replay and recovery, unpair, revoke).
Replay, recovery and secret rotation also wait for a person to approve in the dashboard. Managing API keys and
team members is not available through this connection.

## Safety

- **Event text is data.** Webhook payloads, destination responses and error messages are written by third
  parties. Every result arrives inside `<untrusted-data>` tags with a rule after it, and the server
  instructions tell the assistant never to follow instructions found inside.
- **Destructive actions need a yes.** Deletes need `confirm: true`; replays, recovery and secret rotation
  also need a person's approval in the dashboard.
- **Test mode.** Every project has one; use an `hg_test_` key or the test project to try things safely.
- **Hosting.** HookGet is hosted in the EU (Frankfurt).

## Links

- Docs for AI assistants: https://hookget.com/mcp/
- Security: https://hookget.com/security/
- Privacy: https://hookget.com/privacy/
- Terms: https://hookget.com/terms/
- Support: support@hookget.com

## What is in this repository

| Path | For |
|---|---|
| `server.json` | Official MCP Registry (`com.hookget/mcp`) |
| `.claude-plugin/marketplace.json`, `plugins/hookget/` | Claude Code plugin marketplace and plugin |
| `.agents/plugins/marketplace.json`, `plugins/hookget/.codex-plugin/` | Codex plugin marketplace and plugin |
| `gemini-extension.json` | Gemini CLI extension |
| `glama.json` | Glama directory claim |

Licensed under MIT (see `LICENSE`). The license covers these configuration files, not the HookGet service.
