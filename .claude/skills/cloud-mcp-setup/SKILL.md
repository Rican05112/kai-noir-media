---
name: cloud-mcp-setup
description: Add an MCP server to this repo and get it working in a Claude Code cloud session - write .mcp.json, commit through a PR, allow the server's host on the environment's network, get the user signed in, and verify the tools load. Use when the user runs or pastes `claude mcp add ...`, asks to add/connect an MCP server, or a configured server fails with ERR_PROXY_TUNNEL, a 403 from the proxy, or "requires authentication".
---

# Cloud MCP Server Setup

## 1. Add it to the project config

- In a cloud session, `claude mcp add` may be blocked as self-modification, and its default local scope wouldn't persist anyway. Write the entry into `.mcp.json` at the repo root instead (project scope), after the user has asked for it.
- HTTP server:
  ```json
  "<name>": { "type": "http", "url": "https://host/path" }
  ```
- stdio server: `{ "command": "npx", "args": ["-y", "<pkg>@<exact-version>", ...] }`. Pin the version.
- Keep existing entries, validate with `python3 -m json.tool .mcp.json`, commit to the session's feature branch, push, and open a PR only if the user asks. Before opening one, check the branch isn't already merged (`git log origin/main`); if it is, start a fresh branch from main.

## 2. Network access

- Symptom: the server fails with `ERR_PROXY_TUNNEL` / proxy 403 "no rule or network setting allows this host", and `curl -sS -o /dev/null -w "%{http_code}" https://<host>/...` prints `000` with "CONNECT tunnel failed, response 403".
- Fix: call `get_environment`, then `update_environment` with `add_allowed_hosts: ["<exact host>"]`, copying `environment_name` and `applies_to` exactly. Tell the user in one sentence what you're adding and why before calling; they approve the prompt. Exact hostnames only, never `unrestricted`.
- Re-run the curl: any HTTP status (e.g. 405 for a GET on an MCP endpoint) means the host is reachable.

## 3. Sign-in

- Many servers (e.g. Robinhood) use OAuth. Claude can't start it from a cloud session, and the user must never paste codes or tokens into chat.
- Retry the connection with a ToolSearch query containing the server name; an existing sign-in may already be held.
- Otherwise the user signs in either via the claude.ai connector settings (if the service is offered as a connector) or on their own computer: `claude` in the repo → `/mcp` → pick the server → browser login.
- A claude.ai connector for the same service (e.g. `mcp__Robinhood__*`) works independently of the `.mcp.json` entry. Use whichever loads.

## 4. Verify

- ToolSearch for the server's tools; load one read-only tool and call it (e.g. list accounts).
- Report to the user: config committed (branch/PR), host allowed, sign-in status, and which tools are live. Never claim a step worked without having seen it work.

## Known servers in this repo

| Name | Transport | Host | Notes |
|---|---|---|---|
| `rea` | stdio | npm `rea-agents@6.8.0` | reverse-engineering tools |
| `robinhood-trading` | http | `agent.robinhood.com` | OAuth sign-in; trading via `robinhood-invest` skill |
