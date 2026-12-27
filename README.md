# AgenticPress (`org.agenticpress/mcp` & Skill)

[![AgenticPress MCP connector](https://glama.ai/mcp/connectors/org.agenticpress/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/org.agenticpress/mcp)

Zero-auth, zero-cookie remote **MCP server** and standardized **Agent Skill (`SKILL.md`)** giving AI coding agents (Cline, Claude Code, Cursor, Codex, Antigravity, OpenCode) live, primary-sourced verification across **33 official vendor sources** (OpenAI, Anthropic, Google Gemini, xAI Grok, Cohere, DeepSeek, AWS Bedrock, Azure OpenAI, Google Vertex AI, Kubernetes, Node.js, Python, Go, PostgreSQL, Ubuntu, Alpine, GitHub Actions, Cloudflare, GCP, AWS Lambda, Vercel, Stripe, MCP Spec, EU AI Act, and NIST AI RMF) with SHA-256 provenance from [AgenticPress](https://agenticpress.org).

## MCP Setup (Zero-Auth Remote Streamable HTTP)

No local build, no API keys, no environment variables, and no user account required. See [`llms-install.md`](./llms-install.md) for automated agent setup instructions.

### Cline / VS Code (`cline_mcp_settings.json`)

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

### Claude Code CLI

```bash
claude mcp add --transport http agenticpress https://agenticpress.org/mcp
```

### Cursor (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "agenticpress": {
      "url": "https://agenticpress.org/mcp"
    }
  }
}
```

## Available Read-Only MCP Tools (9)

- `check_status` — Verify a single AI model ID, runtime version, cloud limit, or compliance deadline (with verdict, replacement, cutoff date, and `source_sha256`).
- `check_batch` — Audit up to 25 targets in a single call.
- `get_recommended` — Fetch canonical active AI models (`openai`, `anthropic`, `gemini`, `xai`, `deepseek`) and Active LTS runtimes.
- `get_upcoming_deadlines` — List upcoming shutdowns, EOLs, and compliance deadlines.
- `get_latest_updates` — Fetch the most recently verified changes across all 33 sources.
- `get_entity` — Retrieve structured claims for a tracked vendor/topic slug.
- `get_entity_history` — Inspect change and supersession history over time.
- `list_entities` — Browse all 33 tracked official domains.
- `search_claims` — Search across verified active claims.

## Agent Skill Install

```bash
npx skills add agenticpress-org/agenticpress-skill
```

Or fetch directly:

```bash
mkdir -p .agent/skills/agenticpress && curl -fsSL https://agenticpress.org/skill.md -o .agent/skills/agenticpress/SKILL.md
```

## CLI & GitHub Action

```bash
npx --yes agenticpress-check --json
```

See [`agenticpress-org/agenticpress-check`](https://github.com/agenticpress-org/agenticpress-check) for the zero-dependency CI scanner and GitHub Action.

## Endpoints & Directory Listings

| Surface | URL |
| :--- | :--- |
| Streamable HTTP MCP | `https://agenticpress.org/mcp` |
| Fresh Data API | `https://agenticpress.org/api` |
| Trust & SHA-256 Provenance | `https://agenticpress.org/trust.json` |
| Full Corpus (`/llms-full.txt`) | `https://agenticpress.org/llms-full.txt` |
| OpenAPI 3.1 Spec | `https://agenticpress.org/openapi.json` |
| REST Check API | `https://agenticpress.org/api/check?target=gpt-5` |
| LobeHub Marketplace | `https://lobehub.com/mcp/agenticpress-mcp` |
| Glama Connector | `https://glama.ai/mcp/connectors/org.agenticpress/mcp` |
