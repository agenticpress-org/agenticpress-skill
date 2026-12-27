# AgenticPress MCP Server — Installation Guide for Cline & AI Agents

This is a **remote, zero-auth, read-only Streamable HTTP MCP server** (`org.agenticpress/mcp`).
No local cloning, building, package installation, API keys, or environment variables are required.

## 1. Add to `cline_mcp_settings.json`

Add the following entry under `"mcpServers"` in Cline's MCP settings file:

```json
{
  "mcpServers": {
    "agenticpress": {
      "type": "streamableHttp",
      "url": "https://agenticpress.org/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

## 2. Verify Connection

No restart or credentials are required. Verify the connection by calling either:

- `list_entities` (returns all 33 tracked official vendor/runtime/cloud/policy domains)
- `check_status` with `{ "target": "gpt-4o" }` or `{ "target": "node 22" }`

Expected result: structured JSON containing `verdict`, `action`, `replacement`, `source_url`, `source_sha256`, and `last_verified_at`.

## 3. Troubleshooting

- Ensure the transport type is set to **`streamableHttp`** (not legacy `sse` or `stdio`).
- The server is strictly read-only (`POST https://agenticpress.org/mcp`); `GET /mcp` returns `405 Method Not Allowed` by design in stateless mode.
- Health check endpoint: `GET https://agenticpress.org/health` returns `{"status":"ok"}`.
