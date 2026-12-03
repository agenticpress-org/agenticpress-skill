# AgenticPress Skill (`agenticpress`)

Standardized Agent Skill (`SKILL.md`) giving AI coding agents (Claude Code, Cursor, Codex, Antigravity, OpenCode) zero-auth access to primary-sourced AI model deprecations, runtime EOL schedules, hard cloud quotas, and compliance deadlines from [AgenticPress](https://agenticpress.org).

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
| Trust & SHA-256 Provenance | `https://agenticpress.org/trust.json` |
| Full Corpus (`/llms-full.txt`) | `https://agenticpress.org/llms-full.txt` |
| OpenAPI 3.1 Spec | `https://agenticpress.org/openapi.json` |
| REST Check API | `https://agenticpress.org/api/check?target=gpt-5` |
