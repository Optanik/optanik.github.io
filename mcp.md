---
title: Optanik MCP server for Claude, ChatGPT, Cursor and VS Code
---


Connect an AI assistant to an [Optanik](https://optanik.com) workspace through the Model Context Protocol (MCP). Ask in plain English and the assistant uses Optanik's **121 MCP tools** to answer or act:

> *"Which computers are offline or missing patches?"*
> *"Show me the BitLocker recovery key for HQ-DESK-04."*
> *"Open a ticket for the printer on the second floor and assign it to Sam."*
> *"Which devices have less than 10% disk free?"*

| | |
|---|---|
| **Server URL** | `https://app.optanik.com/mcp` (Streamable HTTP) |
| **Small-model URL** | `https://app.optanik.com/mcp-lite` (a 10-tool set for local or smaller models) |
| **Sign-in** | OAuth in the browser, or `Authorization: Bearer opt_mcp_...` key |
| **Scope** | One workspace per connection, **Read-only** or **Full access** |
| **Covers** | Devices, patches, security and BitLocker, automations, files, software, networking, Optanik Domain, DNS, tickets, Keyring vault, reports, logs |
| **Tool list** | [TOOLS.md](https://github.com/Optanik/optanik-mcp/blob/main/TOOLS.md), generated from the [live catalog](https://app.optanik.com/api/public/mcp-catalog) |

This repo holds setup instructions and examples. The server itself is hosted by Optanik, so there is nothing to install or run.

## 1. Get an Optanik workspace

Optanik is free for homelabs and personal use up to 30 computers, and free on one machine for a business. [Create an account](https://app.optanik.com/login?mode=register&type=personal), install the agent on a computer, or try the [live demo](https://demo.optanik.com) first.

## 2. Connect your AI app

### Claude (claude.ai and Claude Desktop)

Settings → **Connectors** → **Add custom connector** → URL `https://app.optanik.com/mcp`. Sign in to Optanik in the browser window that opens and approve one workspace.

### ChatGPT

Settings → **Apps & Connectors** → create a connector with URL `https://app.optanik.com/mcp` and OAuth authentication, then sign in to Optanik and approve a workspace. (Custom connectors need ChatGPT's developer mode on some plans.)

### Claude Code

```sh
# OAuth (opens the browser)
claude mcp add --transport http optanik https://app.optanik.com/mcp

# or with a key from Optanik → Settings → MCP Access
claude mcp add --transport http optanik https://app.optanik.com/mcp \
  --header "Authorization: Bearer $OPTANIK_MCP_KEY"
```

### Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project). See [examples/cursor-mcp.json](https://github.com/Optanik/optanik-mcp/blob/main/examples/cursor-mcp.json).

```json
{
  "mcpServers": {
    "optanik": {
      "url": "https://app.optanik.com/mcp",
      "headers": { "Authorization": "Bearer opt_mcp_YOUR_KEY" }
    }
  }
}
```

Use either a key or the Connect/OAuth card, not both.

### VS Code (GitHub Copilot agent mode)

Add `.vscode/mcp.json`. VS Code asks for the key once and stores it securely. See [examples/vscode-mcp.json](https://github.com/Optanik/optanik-mcp/blob/main/examples/vscode-mcp.json).

```json
{
  "inputs": [
    { "type": "promptString", "id": "optanik-key", "description": "Optanik MCP key (opt_mcp_...)", "password": true }
  ],
  "servers": {
    "optanik": {
      "type": "http",
      "url": "https://app.optanik.com/mcp",
      "headers": { "Authorization": "Bearer ${input:optanik-key}" }
    }
  }
}
```

### Any other MCP client

Streamable HTTP transport, URL `https://app.optanik.com/mcp`, header `Authorization: Bearer opt_mcp_...`. Local models with small context windows should use `https://app.optanik.com/mcp-lite`.

## 3. Read-only or Full access

Create keys in Optanik under **Settings → MCP Access**. Every key is tied to one workspace and one access level:

- **Read-only** can inspect inventory, health, reports, notifications, software, patches, logs, tickets and Keyring entries. It cannot create, change, run, deploy or delete anything.
- **Full access** can also change the workspace: deployments, reboots, patching, networking, scripts, files, tickets and automations.

Start with Read-only. A model can misread a request or invent a device name, and with Full access the wrong action still runs. Use a separate named key for each app, set an expiry, and revoke any key you no longer trust. Stored secrets are masked unless the key also has the `secrets:read` scope, and every reveal is audit-logged.

## Prefer plain HTTP?

The same workspace operations are available as a REST API with `opt_rest_` keys. See [optanik-api-examples](https://github.com/Optanik/optanik-api-examples) and the [API guide](https://app.optanik.com/api-guide).

## Links

- [MCP guide](https://app.optanik.com/mcp-guide) · [REST API guide](https://app.optanik.com/api-guide)
- [Optanik](https://optanik.com) · [Pricing](https://optanik.com/pricing) · [Live demo](https://demo.optanik.com)
- Issues with this repo: open an issue here. Security reports: security@optanik.com
