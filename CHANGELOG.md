# Changelog

Changes to Context's MCP servers and to this repository, newest first. Dates are UTC. The format is loosely
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

[TOOLS.md](TOOLS.md) is regenerated from the servers' own `tools/list` answers whenever their tools change.

## 2026-12-23

### Added

- You can now make your own key for the investigation server (`/api/mcp`), on Context's
  [MCP Setup](https://context.everydaysecurity.ai/mcp-setup) page under **Your keys**. Use it to connect Cursor, or any
  app that can send a header, with `X-API-Key` or `Authorization: Bearer`. The key acts as you, works only on this
  server, is shown once and can be revoked at any time. It can't use `search_business_records`, which needs the browser
  sign-in. Browser sign-in is unchanged.
- `list_lookalike_groups` and `get_lookalike_group` on the investigation server (`/api/mcp`): groups of suspicious
  domains from the last week whose names are built the same way, largest first. Look them up by domain, registry or text,
  then read a group's domains, 100 to a page. Both are read-only and also work with a key. The server now has 13 tools.
- `get_fact` on a domain can now include `mail_without_website: "true"` in the profile's attributes: the domain has mail
  servers but no website address of its own (`www` is not checked). This is a neutral fact, common for legitimate companies.

### Fixed

- The README now gives the right number of tools on the investigation server.

## 2026-12-01

### Added

- `enqueue_crawl` and `start_investigation` accept an optional `platform` (`android` or `desktop`) to choose the device
  class the crawler uses, and an optional `warm` flag (desktop only) that browses a few ordinary pages first so the
  session looks lived-in. Warming adds up to about 30 seconds. A device class that is not available is refused with the
  crawler's reason.
- `get_crawl` now reports the `platform` the crawl ran on and, when the crawl was warmed, a `warm` object.

## 2026-11-29

### Added

- `get_fact` on a domain now includes `blocklist_count` in the profile's attributes: how many community blocklists list
  the domain. Only the count is returned, never which lists. If the count cannot be read, the profile carries
  `blocklist_count_unavailable: "true"` instead.

## 2026-11-18

### Changed

- The scam check server now has a home at `https://api.everydaysecurity.ai/mcp/check`, and the checks REST API at
  `https://api.everydaysecurity.ai/v1/checks`. The setup guides and configs here use the new address. The old
  `https://context.everydaysecurity.ai/api/mcp/check` address keeps working, so existing setups need no change. The
  investigation server stays at `https://context.everydaysecurity.ai/api/mcp`.

## 2026-11-06

### Added

- `request_feature` on the investigation server (`/api/mcp`): ask the Context team for a capability Context does not
  have yet, with a title, the problem in your words and optional supporting documentation. The request appears under
  Your feedback in Context, where you can follow what comes of it. The server now has 11 tools.

## 2026-10-31

### Changed

- A request with no credentials to `/api/mcp` or `/api/mcp/check` still gets `401` with the same sign-in pointer, but
  the body now says where to sign up and what the server needs, as both a JSON error (`account_required`, with
  `sign_up_url`) and a JSON-RPC error. Requests that send a key or token are answered as before.

## 2026-10-29

### Added

- Listed in the official [MCP Registry](https://registry.modelcontextprotocol.io/) as `ai.everydaysecurity/context`
  (version 1.0.0), pointing at the investigation server.
- Initial public release: setup guides and configs for Claude Code, Claude Desktop, Cursor, VS Code and generic
  streamable-HTTP clients, a worked example per indicator type, and the generated tool reference for both
  servers. The investigation server (`/api/mcp`) has 10 tools and the scam check server (`/api/mcp/check`) has 2.
