# Cursor

Connect Cursor with a key you make yourself. Once you've accepted the license, open
[MCP Setup](https://context.everydaysecurity.ai/mcp-setup) in Context and create one under **Your keys**. It's shown
once.

Put [`mcp.json`](mcp.json) in `~/.cursor/mcp.json` to use it in every project, or in `.cursor/mcp.json` for one
project, with your key in place of `ctx_live_YOUR_KEY`. The key acts as you, and can use every tool except
`search_business_records`, which needs the browser sign-in.

Don't commit a project-level `.cursor/mcp.json` that contains a real key.

For the scam check server, use the URL `https://api.everydaysecurity.ai/mcp/check` and the header
`"Authorization": "Bearer ctx_live_YOUR_AGENT_KEY"`, with an agent key from **Integrations → Agents**.
