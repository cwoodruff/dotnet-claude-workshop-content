---
label: Before You Begin
icon: checklist
order: 1930
tags: [day-2]
---

# Before You Begin

> **Summary — what this page covers**
> The Day 2 pre-flight. The key difference from Day 1: this day runs on the **Anthropic API
> (pay-as-you-go)**, which is **separate from a Pro/Max subscription** — an API key is required.
> It also covers the Docker dependency (Qdrant + TestContainers) and the **free/local embedding
> alternative** (Ollama) so the RAG section doesn't require a paid OpenAI key. Get everything
> ready before 9:00 AM.

## API access (read carefully — this is different from Day 1)

> Day 2 calls the Anthropic **API**, so every attendee needs an **API key from the Anthropic
> Console**. That's how the SDK authenticates. Your Claude plan decides whether you pay for the calls:
> **Max and Team plans now include monthly API credits; Pro and Free do not.**

| Your plan | API credit included | What to do before Day 2 |
|---|---|---|
| **Max 5x** | $100 per month | Link a Console organization (steps below), then create a key in it |
| **Max 20x** | $200 per month | Same as Max 5x |
| **Team** | $20 per Standard seat, $100 per Premium seat, pooled, up to $500 per month | An admin links the Console organization; create your key there |
| **Pro or Free** | None | Create a Console account and add a payment method (pay-as-you-go) |

**Claiming the credit (Max and Team).** On claude.ai, open **Settings → Billing → API credits** (Team:
**Organization settings → Billing**) and **Link organization** to one Console organization. The plan
must be at least 7 days old. The credit lands in that organization's Console balance, is spent before
any credit you buy, and resets monthly (no rollover). It covers API calls and `claude -p` run with an
API key from that organization (Lab 5's CI workflows). It does **not** cover interactive Claude Code,
which your plan already includes.

**Trial credit.** New Console accounts may get a small one-time credit; Anthropic doesn't publish the
amount, so don't plan the day around it.

| Service | Cost | Notes |
|---|---|---|
| Anthropic API key (Console) | Plan credit or pay-as-you-go | **Required for every section.** Expect a few dollars of usage across the five labs on Opus 5.5. |
| OpenAI embedding key (Section 3) | Pay-as-you-go | Used by the RAG embedding step. **Free alternative below.** |

> **Free-first note:** to keep the RAG section on free/local infrastructure, swap the OpenAI
> embedding call for a local model via **Ollama** (`nomic-embed-text`, 768-dim) behind the same
> `EmbeddingService` interface, and set the Qdrant vector size to match (768). Install Ollama, then:
>
> ```bash
> ollama pull nomic-embed-text     # download the embedding model (~270 MB)
> ollama serve                     # run the local server on http://localhost:11434
> ```
>
> No OpenAI key required. You'll point `EmbeddingService` at the local endpoint in Section 3.

## Machine prerequisites

- [ ] **.NET 10 SDK** + the BookTracker solution, building. Day 2 continues from the end of Day 1 —
      the **`src/c4/BookTracker`** checkpoint. `cd` into it (or keep using your Day 1 working copy if
      it's already at the `c4` state). Day 2's labs run `c4` → `c10`, each starting from the previous
      checkpoint folder.
- [ ] **Anthropic API key** set via user-secrets (don't commit it)
- [ ] **Docker Desktop running** — needed for Qdrant (Section 3) and TestContainers (Section 5).
      Pull the image ahead of time so the lab doesn't wait on a download: `docker pull qdrant/qdrant`.
- [ ] **(Optional, free path)** Ollama installed with `nomic-embed-text` pulled

From `src/c4/BookTracker/` (Day 2's starting checkpoint):

```bash
dotnet user-secrets init --project BookTracker.Api
dotnet user-secrets set "Anthropic:ApiKey" "sk-ant-..." --project BookTracker.Api
```

## A note on cost

Expect **a few dollars** of API usage across the five labs, mostly on Opus 5.5. That fits easily inside
a Max or Team plan's monthly API credit; on Pro or Free it's pay-as-you-go. The `AiAuditLog` from Section 6
records the estimated cost of every call. **Prompt caching** (Section 1) and **batch processing**
reduce it further, and using **Sonnet 5.5** for mechanical work keeps it low. See the
[Models & Cost Reference](14-models-cost-reference.md) for current per-token pricing and the
free/local alternatives.
