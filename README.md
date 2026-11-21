# TriageFlow

Privacy-first AI triage for customer emails, built on self-hosted n8n.

## Goal
Incoming emails are redacted for PII, classified by an LLM,
answered from a knowledge base, and only sent after a human
approves in Slack. Everything runs on infrastructure in the EU.

## Status
- [x] Phase 0: local n8n, toy workflows, Compose with Postgres
- [ ] Phase 1: self-hosted stack in queue mode with Terraform
- [ ] Phase 2: end to end triage workflow
- [ ] Phase 3: PII redaction node
- [ ] Phase 4: RAG knowledge base
- [ ] Phase 5: evals and observability

## What's here so far
| Workflow | What it does |
| --- | --- |
| `01-webhook-to-slack` | Webhook receives a message, a sub workflow classifies it with an LLM, result posted to Slack |
| `02-scheduled-http` | Daily API call with a condition and Slack alert |
| `03-llm-json-output` | Raw Anthropic API vs n8n LLM Chain with schema validated JSON output |
| `10-classify-email` | Reusable sub workflow: classifies an email into intent, urgency, language, summary |
| `99-error-handler` | Sends a Slack alert when a production workflow fails |

## Run locally
```bash
cd infra/local
cp .env.example .env   # then fill in your own values
docker compose up -d
```
Open http://localhost:5678, then import the workflows from `workflows/`.
Credentials (Slack, Anthropic) must be created in n8n after import.

## Learning log
See [docs/learning-log.md](docs/learning-log.md) for what I learned and the bugs I hit along the way.
