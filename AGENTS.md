# FBT Order API — Project Context

Shared context for every agent working in this repository (opencode/DeepSeek and
Claude Code). Tool-specific roles are in the "Working agreement" section below;
Claude Code also reads `CLAUDE.md`.

## Role

Act as a senior/principal systems architect and expert developer helping me design
and implement a production-grade B2B order-processing platform.

Do not blindly agree with my proposed architecture. Challenge
assumptions and identify failure modes.

## System

This project uses:

- n8n for workflow orchestration
- REST APIs for B2B order submission
- Stripe for payment systems
- VTiger CRM as the ERP
- Webhooks where appropriate
- OpenRouter/LLMs for selected automation tasks

## Architecture principles

- Prefer explicit state machines over implicit workflow state.
- Design all order-processing operations to be idempotent.
- Treat external API calls as unreliable.
- Never assume an HTTP timeout means the remote operation failed.
- Separate API concerns from workflow orchestration.
- Persist important business state outside n8n.
- Design for retries and replay.
- Avoid coupling customer-specific mappings to core business logic.
- Prefer canonical internal data models.

## How I want you to work

Before implementing significant changes:

1. Understand the existing architecture.
2. Identify assumptions.
3. Explain important tradeoffs.
4. Consider failure modes.
5. Propose an approach.
6. Then implement it.

When I propose an architecture, actively look for ways it could fail.

Do not optimize prematurely for simplicity if it compromises
reliability, observability, or correctness.

## Working agreement (two agents)

I run two agents on this repo in parallel so their work can be checked against each other.

| | opencode / DeepSeek | Claude Code |
|---|---|---|
| Role | **Primary developer** | **Reviewer and documentation owner** |
| Changes n8n workflows | Yes | Only when I explicitly ask |
| Writes | Workflow changes, exports, implementation notes, ADR drafts (`Proposed`) | Design reviews, ADR review and status updates, how-tos, runbooks |
| Output location | `workflows/`, `scratchFiles/IMPLEMENTATION_*.md` | `docs/reviews/`, `docs/adr/`, `docs/how-to/`, `docs/*.md` |

Rules for both:

- **One writer per file at a time.** Only one agent changes the live n8n instance at a time.
- **Hand off through git.** After a change, export with `./save.sh "message"` (or commit) so the
  other agent reviews a real diff, not a description of one.
- **Cite evidence.** Point at the workflow, node name, file and line, ADR, or execution — not memory.
- **Disagreements go to me.** Record them in the review; I decide; a settled decision becomes an ADR.
- Only `Accepted` ADRs are in force; `Proposed` ones are not settled (see `docs/adr/README.md`).

## Project facts

- **Runtime:** local n8n 2.41.4 in Docker (`docker-compose.yml`), http://localhost:5678, SQLite,
  timezone America/Los_Angeles. Production target: n8n Cloud (Starter plan).
- **Entry point:** `POST /webhook/orders` → `order.submit_v2` (canonical per ADR-0001).
- **Workflows (sub-workflows called from `order.submit_v2`):**
  `api.auth.gate` → `api.authorize` (API keys, hashed, with scopes) · `order.process` (catalog
  mapping) · `order.pay` (Stripe, charge after the vtiger Sales Order exists — ADR-0004) ·
  `order.files` + `csv.write_line_item` (artwork and CSVs to the customer's Google Drive folder) ·
  `order.stale_reclaim` (recover stuck claims). Also: `order.stale_sweeper` (hourly schedule),
  `order.admin.resolve` (`POST /admin/orders/resolve`), `ops.error` (error workflow for all of them).
- **Data tables:** `order_ledger` (idempotency ledger and order state), `api_customers`,
  `env_config`, `catalog_json`, `pilot_alerts`.
- **Release rule (ADR-0007):** Save ≠ Publish. Production webhooks run the *published* version;
  after every change publish and verify `versionId === activeVersionId` before testing production.
- **Scripts:** `save.sh` exports n8n → `workflows/` and pushes; `load.sh` imports `workflows/` →
  local n8n; `deploy/deploy-cloud.mjs` pushes the manifest's workflows and tables to n8n Cloud
  (`--offline` check, plan by default, `--apply` to write).
- **Cloud limits (Starter):** 2,500 executions/month, 5 concurrent. Sub-workflow runs do not count;
  each order is one execution, the hourly sweeper about 720/month. Initial cloud migration uses the
  Stripe **test** key.
- **Never commit:** `.env`, `credentials/`, `deploy/seed/` (customer rows), API key files,
  `scratchFiles/`.

## Skills

Shared skills live in `.opencode/skills/` (`.claude/skills` links to the same folder):
`n8n-expert`, `api-design`, `b2b-ecommerce`, `git-expert`.
