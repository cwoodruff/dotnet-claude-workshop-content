---
label: FAQ
icon: question
order: 950
tags: [day-2, faq]
---

# Common Participant Questions

> **Summary — what this page covers**
> Quick answers to the recurring Day 2 questions. Carry over the existing Day 2 FAQ and keep
> answers to a few sentences. The API-vs-subscription confusion is the #1 item — lead with it.

## My Pro subscription works for Claude Code — why do I need an API key today?

Your plan powers **Claude.ai and Claude Code**. Day 2 calls the Anthropic **API** directly, and the API
always authenticates with a **Console key**. What changed: **Max and Team plans now include a monthly
API credit** you link to a Console organization, so on Max or Team the Day 2 calls are covered. **Pro
doesn't include API credit**, so on Pro the calls are pay-as-you-go (a few dollars for the day). See
[Before You Begin](01-before-you-begin.md#api-access-read-carefully--this-is-different-from-day-1).

## Which NuGet package is the official one?

**`Anthropic` (v13.x)** — the package Anthropic maintains. Community options exist (`Anthropic.SDK`,
`Claudia`) and work fine, but we target the official one. ⚠️ The old **`tryAGI.Anthropic` v3.x** is a
different lineage — don't pull it by mistake; migrate/upgrade if you're on it.

## Can I turn thinking off, or force a tool call?

Not on the workshop models. Opus 5.5 always thinks, and both Opus 5.5 and Sonnet 5.5 return 400 for
`thinking: disabled`, a manual thinking budget, and `tool_choice` set to `any` or a named tool. Use
`OutputConfig.Effort` to control how much it thinks, and `tool_choice: auto` with strict tool use
when the input has to match a schema.

## Why register AnthropicClient as a Singleton?

It holds an **`HttpClient`** internally. Registering it Scoped or Transient creates a new socket per
request and leads to **socket exhaustion** under load — the same reason you use `IHttpClientFactory`.
Your `IClaudeService` wrapper can be Scoped; the client underneath is Singleton.

## Do I need an OpenAI key for the RAG section?

No. Use the **free/local path** — **Ollama + `nomic-embed-text`** — behind the same
`EmbeddingService` interface, and set the Qdrant collection's vector size to the model's dimensions
(768). No OpenAI key required.

## How is the C# MCP server different from yesterday's GitHub MCP server?

Yesterday you **used** a server as a host; today you **build** one. Same architecture
(host/client/server; tools/resources/prompts) — you implement the tools in C#, wire them to the
BookTracker database, and expose them over **Streamable HTTP** so any host, including Claude Code,
can call them.

## How do I keep API costs under control?

**Prompt caching** (95% off cached input on Opus/Sonnet 5.5), **batch processing** (~50% off non-interactive work),
**Sonnet 5.5** for mechanical/CI tasks, and **per-request + per-user token budgets**. See the
[Models & Cost Reference](14-models-cost-reference.md).

## How do I actually enforce our AI governance rules?

**Deterministic controls, not prompts** — `PreToolUse` **hooks** (exit 2 to block), **permissions**,
and **managed settings** (org-wide, non-overridable). A prompted "never do X" is a suggestion; a
managed setting is enforcement. This ties straight back to Day 1 Section 2.
