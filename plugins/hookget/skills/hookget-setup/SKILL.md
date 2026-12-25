---
name: hookget-setup
description: "Connect a person to HookGet and take them to their first working result. Use when the user asks to set up, connect, sign up for or get started with HookGet, webhook delivery, live dashboards, heartbeat or uptime monitoring."
---

# Set up HookGet

1. Call `onboarding_status`. If it works, the connection is ready: go to step 3.
2. If it asks for sign-in, tell the user to run the client's sign-in (`/mcp` in Claude Code, `codex mcp login hookget` in Codex). Their browser opens HookGet. Someone without an account chooses **Create account** on that page, and the approval screen opens right after. The user types their own email and password in the browser. Never ask for a password or a key in the chat.
3. Ask one question: what should work first?
   - **Send webhooks:** `create_endpoint` with their HTTPS address, then `test_endpoint`, then `get_event_timeline` to show what their server answered.
   - **See numbers in one place:** `list_source_catalog`, connect one source, then `describe_data` and `suggest_dashboards`.
   - **Know when a job stops:** `set_heartbeat` for the job, `set_alert_channel`, then `test_alert_channel`.
4. Do that one thing to the end and show the result. Then offer the next one.

Work in the test project until the user asks for live traffic. A signing secret is shown once: tell the user to store it in their secret manager, and do not write it into a file in the repository.
