# MCP Server Hacking

What is MCP (model context protocol)?

The Model Context Protocol (MCP) is an open protocol that lets AI applications connect to external tools and data. 

| **Concept** | **BSCP-relevant detail** |
| --- | --- |
| **Transport** | JSON-RPC 2.0 over HTTP POST to a single endpoint (`/mcp`) |
| **Response type** | JSON *or* `text/event-stream` (SSE) — you must send `Accept: application/json, text/event-stream` or the server may reject you |
| **Tool call method** | `tools/call` with `params.name` + `params.arguments` |
| **Session handling** | Older flow: `initialize` → server returns `Mcp-Session-Id` header → **must include it on every later request** |
| **Newer flow** | Stateless; `server/discover` to enumerate |
| **Capability types** | Tools (callable funcs), Resources (read by URI), Prompts (templated) — **all three are API endpoints** |
