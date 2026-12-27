---
name: agenticpress-breakage-shield
description: Verify AI model IDs, runtime/OS EOL dates, CI runner images, cloud quotas, and regulatory deadlines via AgenticPress before writing code or configs. Zero auth, primary-sourced, updated daily.
---

# AgenticPress Breakage Shield Skill

Use AgenticPress (`https://agenticpress.org`) whenever you are about to write code, Dockerfiles, CI workflows, or architecture recommendations containing:
- AI model IDs (OpenAI, Anthropic, Gemini, AWS Bedrock, Azure OpenAI, Google Vertex AI)
- Runtime, database, OS, or Kubernetes versions (Python, Node.js, Go, PostgreSQL, Ubuntu, Alpine, Kubernetes, GitHub Actions runners)
- Hard cloud quotas & payload/timeout limits (Cloud Run, Firestore, Cloudflare Workers/KV/D1/R2, AWS Lambda, Vercel Functions)
- Breaking protocol/API changes & compliance deadlines (MCP spec, Stripe API, EU AI Act, NIST AI RMF)

## Preferred Workflow (MCP Connected)

Connect zero-auth Streamable HTTP MCP at `https://agenticpress.org/mcp` (Official MCP Registry: `org.agenticpress/mcp`):

1. **Choosing a fresh AI model ID or Active LTS runtime:** Call `get_recommended({ provider?, category? })` to fetch verified canonical active models (OpenAI, Anthropic, Gemini, xAI, DeepSeek) and Active LTS runtimes (Node, Python, Go, PostgreSQL, Ubuntu, Alpine, Kubernetes).
2. **Auditing a repository or multiple targets (1 round-trip):** Call `check_batch({ targets: [...] })` with up to 25 targets extracted from `Dockerfile`, `package.json`, `pyproject.toml`, `.github/workflows/*`, and SDK model IDs.
3. **Verifying a single target before coding:** Call `check_status({ target, provider? })`. Act directly on the returned `action`:
   - `DO_NOT_USE` -> Refuse to hardcode; substitute `replacement` and cite `cutoff_date` + `source_url`.
   - `MIGRATE_SOON` -> Warn the user with `days_remaining` and offer `replacement`.
   - `ENFORCE_LIMIT` -> Respect the hard numerical cap stated in `summary`.
   - `SAFE_TO_USE` -> Safe to use.
   - `UNTRACKED` -> Call `list_entities` or `search_claims` to verify scope.
4. **Planning upgrades or releases:** Call `get_upcoming_deadlines({ days: 90, limit: 15 })`.

## Fallback Workflow (No MCP Client — Shell / CI / curl)

All check endpoints are available as zero-auth, edge-cached HTTPS GET JSON:

```bash
# Zero-install full repo audit (structured JSON for coding agents)
npx --yes agenticpress-check --json

# Check a single target (optional &provider=anthropic|openai|aws-bedrock|google|cloudflare)
curl -sf "https://agenticpress.org/api/check?target=gpt-5"

# Batch-check up to 15 targets in one GET request
curl -sf "https://agenticpress.org/api/check?targets=node+22,gpt-5,python+3.12"

# Get current recommended active AI models or LTS runtimes
curl -sf "https://agenticpress.org/api/recommended?provider=openai"
curl -sf "https://agenticpress.org/api/recommended?category=runtime"

# List upcoming breaking deadlines (compact JSON)
curl -sf "https://agenticpress.org/api/deadlines?days=90&limit=15"

# List all tracked domains
curl -sf "https://agenticpress.org/api/entities"
```

## Agent Discovery Endpoints
- Full Knowledge Corpus (all entities & claims): `https://agenticpress.org/llms-full.txt`
- Cryptographic Provenance & SLA Manifest: `https://agenticpress.org/trust.json`
- OpenAPI 3.1 Spec: `https://agenticpress.org/openapi.json`
- MCP Server Card: `https://agenticpress.org/.well-known/mcp/server-card.json`

## Currently Tracked Domains (33)

- `deepseek-api-models` (AI APIs)
- `cloudflare-d1-limits` (Cloud Infrastructure)
- `cloudflare-workers-limits` (Cloud Infrastructure)
- `azure-openai-model-retirements` (AI APIs)
- `vercel-platform-limits` (Cloud Infrastructure)
- `anthropic-current-models` (AI APIs)
- `anthropic-api-deprecations` (AI APIs)
- `openai-current-models` (AI APIs)
- `openai-api-deprecations` (AI APIs)
- `nist-ai-rmf-updates` (AI Regulation)
- `gemini-current-models` (AI APIs)
- `gemini-api-deprecations` (AI APIs)
- `stripe-api-changelog` (Cloud Infrastructure)
- `eu-ai-act-deadlines` (AI Regulation)
- `xai-api-deprecations` (AI APIs)
- `aws-lambda-quotas` (Cloud Infrastructure)
- `kubernetes-release-cycle` (Cloud Infrastructure)
- `google-firestore-quotas` (Cloud Infrastructure)
- `cohere-api-deprecations` (AI APIs)
- `alpine-linux-releases` (Runtimes)
- `cloudflare-r2-limits` (Cloud Infrastructure)
- `cloudflare-kv-limits` (Cloud Infrastructure)
- `google-cloud-run-limits` (Cloud Infrastructure)
- `aws-bedrock-model-lifecycle` (AI APIs)
- `postgresql-release-eol` (Runtimes)
- `mcp-specification-changelog` (AI APIs)
- `xai-current-models` (AI APIs)
- `go-release-cycle` (Runtimes)
- `python-release-cycle` (Runtimes)
- `vertex-ai-model-lifecycle` (AI APIs)
- `github-actions-runner-eol` (Runtimes)
- `ubuntu-lts-lifecycle` (Runtimes)
- `nodejs-release-schedule` (Runtimes)
