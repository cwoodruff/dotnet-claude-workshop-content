---
label: Models & Cost Reference
icon: bookmark
order: 1020
tags: [day-2]
---

# Models & Cost Reference

> **Summary — what this page covers**
> A keeper page: the current model lineup with per-token pricing, the cost-reduction levers, and
> a clear map of what genuinely needs paid access versus where a free/local alternative works.
> Verify the rates against current pricing before the event.

***Free-first: default to free/local where possible; pay only where it's genuinely required.***

## Model lineup & pricing

Per million tokens, input / output, from the Claude API pricing page (checked 2026-11-27; verify
again before the event).

| Model | Input / Output (per 1M tokens) | Cache read | Use for |
|---|---|---|---|
| Claude Opus 5.5 | $4 / $20 | $0.20 | The BookTracker app, Day 1 main session, judgment work |
| Claude Sonnet 5.5 | $2 / $10 | $0.10 | CI review, release notes, mechanical subagents |
| Claude Haiku 5.5 | $0.10 / $0.50 | $0.01 | Not used in this workshop. Rates rise to $0.50 / $2.50 for prompts over 100k tokens |

`AiCost.cs` (Section 6) uses these standard rates for the audit log's cost estimate. It skips the
cache discount and Haiku's over-100k tier, so treat it as an estimate.

## Cost-reduction levers

- **Prompt caching**: cache reads cost 5% of the input rate on Opus 5.5 and Sonnet 5.5 (95% off the
  cached prefix, which must be at least 512 tokens) (Section 1).
- **Batch processing**: 50% off input and output for non-interactive workloads.
- **Model choice**: Sonnet 5.5 for CI reviews and mechanical tasks, half the price of Opus (Section 5).
- **Token budgets**: per-request `MaxTokens` cap plus a per-user daily budget (Section 6).

## Paid vs free/local map

| Capability | Needs paid? | Free / local alternative |
|---|---|---|
| Claude API calls (all sections) | **Yes**: a Console API key | Max and Team plans include a monthly API credit that covers it |
| RAG embeddings (Section 3) | OpenAI key by default | **Ollama + `nomic-embed-text` (768-dim)** behind the same interface |
| Vector store (Section 3) | No | **Qdrant** in Docker (local) |
| Integration test infra (Section 5) | No | **TestContainers** (local Docker) |
| Claude Code (Day 1) | Pro min ($20/mo) | (not on Free) |

> **Remember:** Day 2 always needs a **Console API key**. **Max** ($100 or $200 a month) and **Team**
> (up to $500 pooled) plans include monthly API credits: link a Console organization from claude.ai
> **Settings → Billing → API credits**. **Pro and Free** include none, so Day 2 is pay-as-you-go,
> about a few dollars for the workshop.
