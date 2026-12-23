# Connecting a client

Context has two MCP endpoints. Both use the streamable HTTP transport.

| Endpoint | What it's for | How you authenticate |
|---|---|---|
| `https://context.everydaysecurity.ai/api/mcp` | Investigations: indicator lookups, crawls and their evidence, autonomous investigations, business-record search | Browser sign-in (OAuth) in Claude Code and VS Code. In other clients, an MCP key sent as a header. |
| `https://api.everydaysecurity.ai/mcp/check` | Scam checks only: `check_scam` and `get_check` | An agent key, sent as a bearer token |

**Before you start:** you need a Context account with the free license accepted. Sign up at
https://context.everydaysecurity.ai and accept the license there. With browser sign-in you can also connect
first: until you accept, each tool call answers with a message telling you where to.

## Which method does my client use?

That depends on the client, not on you. Browser sign-in works in Claude Code and VS Code. Another client may fail
to sign in with an unhelpful error. If it can send a header, use a key instead.

| Client | Method | Config |
|---|---|---|
| Claude Code | Browser sign-in | [claude-code/](claude-code/) |
| VS Code (Copilot agent mode) | Browser sign-in | [vscode/mcp.json](vscode/mcp.json) |
| Cursor | API key header | [cursor/mcp.json](cursor/mcp.json) |
| Claude Desktop | API key header, through a local bridge | [claude-desktop/](claude-desktop/) |
| Any other streamable HTTP client | API key header | [streamable-http/](streamable-http/) |

**Getting an MCP key for `/api/mcp`.** Make one yourself. Once you've accepted the license, open
[MCP Setup](https://context.everydaysecurity.ai/mcp-setup) in Context and, under **Your keys**, name the app and choose
**Create key**. The key is shown once and starts with `ctx_live_`. Send it as `X-API-Key: ctx_live_...` or
`Authorization: Bearer ctx_live_...`.

- It acts as you, under your license and weekly limits. Anyone who has it can use Context as you do through this
  server, so keep it out of shared config files and repositories.
- It can use every tool on the investigation server except `search_business_records`, which needs the browser
  sign-in. That tool is left out of the list your client sees.
- You can hold up to 20. Revoke one on the same page and it stops working at once.

**Getting an agent key for `/mcp/check`.** Make one yourself in Context under **Integrations → Agents**. It
is shown once and starts with `ctx_live_`. An agent key can run scam checks and nothing else, and you can revoke
one without affecting the others.

The two kinds of key look alike but aren't interchangeable: an MCP key doesn't work on the scam check server, and an
agent key doesn't work on the investigation server.

Every snippet here uses a placeholder such as `ctx_live_YOUR_KEY`. None of them contains a real credential.
