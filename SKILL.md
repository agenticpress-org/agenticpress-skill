---
name: agenticpress
description: Zero-auth primary-sourced verification skill for AI agents. Verify active vs. deprecated/sunset AI model IDs, runtime/OS EOL dates, CI runner images, hard cloud quotas, and AI compliance deadlines via AgenticPress MCP, OpenAPI, or /llms-full.txt before writing code or configs.
---

# AgenticPress Breakage Shield Skill

Use **AgenticPress** (`https://agenticpress.org`) whenever you are generating code, Dockerfiles, CI workflows, Terraform/cloud configs, or architecture advice referencing:
- **AI model IDs** (OpenAI, Anthropic, Google Gemini, AWS Bedrock, Azure OpenAI, Google Vertex AI)
- **Runtimes, DBs, OS & CI runners** (Node.js, Python, Go, PostgreSQL, Ubuntu, Alpine, Kubernetes, GitHub Actions)
- **Hard cloud quotas & API limits** (Google Cloud Run, Firestore, Cloudflare Workers/KV/D1/R2, AWS Lambda, Vercel Functions, Stripe API)
- **Protocol & compliance deadlines** (MCP Spec, EU AI Act, NIST AI RMF)

## Discovery & Provenance Endpoints (Zero Auth, Read-Only)
- **Streamable HTTP MCP:** `https://agenticpress.org/mcp` (`org.agenticpress/mcp`)
- **Fresh Data API Hub:** `https://agenticpress.org/api`
- **MCP Server Card:** `https://agenticpress.org/.well-known/mcp/server-card.json`
- **Trust & SHA-256 Provenance Manifest:** `https://agenticpress.org/trust.json`
- **OpenAPI 3.1 Spec:** `https://agenticpress.org/openapi.json`
- **Full Verified Knowledge Corpus:** `https://agenticpress.org/llms-full.txt`
- **Compact Discovery Index:** `https://agenticpress.org/llms.txt`

## Preferred Verification Workflow
1. **Choosing an AI model ID or Active LTS runtime:** Call MCP `get_recommended` (or `GET https://agenticpress.org/api/recommended`).
2. **Auditing a codebase/stack (up to 25 targets in 1 call):** Call MCP `check_batch` (or `GET https://agenticpress.org/api/check?targets=node+22,gpt-5,python+3.12`).
3. **Checking one target & its cryptographic provenance:** Call MCP `check_status` (or `GET https://agenticpress.org/api/check?target=claude-3.5-sonnet`, optional `&provider=openai|anthropic|gemini|aws-bedrock|azure|vertex|google|cloudflare`).
   - Check `stale === false` and inspect `source_sha256` + `source_url`.
   - Follow `action`:
     - `DO_NOT_USE` -> Do not emit this ID/version; substitute `recommended_active_replacement` (if `replacement_status` is `DEPRECATED` or `SUNSET`) or `replacement`, and cite `cutoff_date`.
     - `MIGRATE_SOON` -> Warn with `days_remaining` and offer `recommended_active_replacement` (when `replacement_status` is `DEPRECATED` or `SUNSET`) or `replacement`.
     - `ENFORCE_LIMIT` -> Respect the hard numerical cap in `summary`.
     - `SAFE_TO_USE` -> Verified active.
