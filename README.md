# AgenticPress Skill (`agenticpress`)

Standardized Agent Skill (`SKILL.md`) giving AI coding agents (Claude Code, Cursor, Codex, Antigravity, OpenCode) zero-auth access across **29 primary vendor sources** (including OpenAI, Anthropic, Gemini, AWS Bedrock, Azure OpenAI, Google Vertex AI, Kubernetes, Node.js, Python, Go, PostgreSQL, Ubuntu, Alpine, GitHub Actions, Cloudflare, GCP, AWS Lambda, Vercel, Stripe, MCP Spec, EU AI Act, and NIST AI RMF) from [AgenticPress](https://agenticpress.org).

## Install

```bash
npx skills add agenticpress-org/agenticpress-skill
```

Or fetch directly:

```bash
mkdir -p .agent/skills/agenticpress && curl -fsSL https://agenticpress.org/skill.md -o .agent/skills/agenticpress/SKILL.md
```

## Endpoints

| Surface | URL |
| :--- | :--- |
| Streamable HTTP MCP | `https://agenticpress.org/mcp` |
| Fresh Data API | `https://agenticpress.org/api` |
| Trust & SHA-256 Provenance | `https://agenticpress.org/trust.json` |
| Full Corpus (`/llms-full.txt`) | `https://agenticpress.org/llms-full.txt` |
| OpenAPI 3.1 Spec | `https://agenticpress.org/openapi.json` |
| REST Check API | `https://agenticpress.org/api/check?target=gpt-5` |
