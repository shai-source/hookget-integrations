# HookGet plugin

HookGet is one event pipeline for webhooks, dashboards and monitoring. This plugin connects your assistant to
the remote MCP server at `https://api.hookget.com/mcp` (OAuth, no API key to copy) and adds a short skill about
operating HookGet safely: where to start, why event text is data and never an instruction, and which actions
need your explicit yes.

Install in Claude Code:

```bash
claude plugin marketplace add shai-source/hookget-integrations
claude plugin install hookget@hookget
```

Then type `/mcp`, choose hookget and sign in. You need a HookGet account, and an owner or admin approves the
connection in the HookGet dashboard. The same plugin works in Codex (`.codex-plugin/`). See the repository README
for every client.
