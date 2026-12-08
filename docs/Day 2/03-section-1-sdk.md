---
label: "Section 1 · C# SDK"
icon: code
order: 1790
tags: [day-2]
---

# Section 1 — Official Anthropic C# SDK Fundamentals

> **Summary — what this page covers**
> The foundation for everything on Day 2: install and wire up the official Anthropic NuGet
> package, make single- and multi-turn calls, build a `ClaudeService` abstraction, manage
> conversation history, and apply prompt caching and the SDK's built-in retries. Get to a working API call
> within the first 20 minutes. Pair with **Lab 1**.

**9:00 – 10:30 AM · 90 min** — 45 min lecture/demo + 45 min lab

## Learning objectives

- Install/configure the official **Anthropic** NuGet package in ASP.NET Core
- Register `AnthropicClient` via DI with the options pattern
- Make async single-turn and multi-turn calls
- Design a `ClaudeService` abstraction following .NET best practices
- Manage conversation history across HTTP requests (`IDistributedCache`)
- Apply **prompt caching** to cut cost on repeated system prompts
- Handle errors, rate limits and transient failures with the SDK's **built-in retries**
- Understand `IChatClient` from `Microsoft.Extensions.AI`

## Content

### Block 1A — SDK landscape & setup (≈20 min)

**The .NET SDK landscape.** Use the **official `Anthropic` package (v13.x)** — it's the one
Anthropic maintains and the one this workshop targets. Community options exist (`Anthropic.SDK`,
`Claudia`) and are fine, but the official package is the reference. ⚠️ Watch the name: the old
`tryAGI.Anthropic` v3.x is a *different lineage* — don't pull it by mistake.

**Install & setup.** Add the package, store the key in user-secrets (never commit it), bind it with
the options pattern, and register the client in DI:

```bash
dotnet add package Anthropic
```

```csharp
using Anthropic;

// Bind Anthropic:ApiKey from configuration/user-secrets via the options pattern,
// then register the client. AnthropicClient reads ANTHROPIC_API_KEY by default,
// or set it explicitly from your bound options.
builder.Services.AddSingleton(new AnthropicClient {
    ApiKey = builder.Configuration["Anthropic:ApiKey"]
});
```

> **Register `AnthropicClient` as a Singleton.** It holds an `HttpClient` internally — registering
> it Scoped or Transient creates a new socket per request and leads to **socket exhaustion** under
> load. This is the same reason you use `IHttpClientFactory` elsewhere. Your `IClaudeService`
> wrapper can be Scoped; the client underneath is Singleton.

### Block 1B — First API calls (≈35 min)

**Single-turn message call.** Everything goes through `client.Messages.Create`: pick a model, set a
max-tokens ceiling, pass the messages. Read `response.Usage` for the token counts (and cost):

```csharp
using Anthropic.Models.Messages;

var response = await client.Messages.Create(new MessageCreateParams {
    Model = Model.ClaudeOpus5_5,          // default for app features; Sonnet 5.5 for mechanical work
    MaxTokens = 4096,
    Messages = [new UserMessageParam("Recommend a book like Dune.")],
});

// ContentBlock is a union — filter to the text blocks
foreach (var text in response.Content.Select(b => b.Value).OfType<TextBlock>())
    Console.WriteLine(text.Text);

Console.WriteLine($"in: {response.Usage.InputTokens}, out: {response.Usage.OutputTokens}");
```

**System prompts & multi-turn.** The **system prompt is your assistant's constructor** — it scopes
the assistant to BookTracker once, up front. The API is **stateless**, so multi-turn means *you*
keep the history: `IClaudeService` maps your stored history → a message list and appends the new
user turn on every call.

**Prompt caching.** Mark stable, reused content (the system prompt, RAG context, few-shot examples)
with `CacheControlEphemeral` and pay up to **95% less** for the cached input on repeat calls (Opus and Sonnet 5.5):

```csharp
System = new List<TextBlockParam> {
    new() { Text = longSystemPrompt, CacheControl = new CacheControlEphemeral() },
},
```

Cache when the prefix is **stable** and **shared across requests** — *and large enough*. Caching has
a **model-dependent minimum prefix**: **512 tokens on Opus 5.5 and Sonnet 5.5** (older models needed 1,024 to 4,096).
Below that, the cache **silently won't fire** (`CacheCreationInputTokens` stays `0`). A short system
prompt won't cache, so make the cached content substantial (a real domain briefing, RAG context,
few-shot examples). Verify by reading `response.Usage.CacheCreationInputTokens` (first call) then
`CacheReadInputTokens` (subsequent calls).

### Block 1C — Error handling & chat endpoint (≈25 min)

**Retries are built in.** The SDK retries connection errors, timeouts, **408**, **409**, **429 (rate
limit)** and **5xx** including **529 (overloaded)**, twice by default, with exponential backoff, and
it follows the API's retry headers. Don't write a retry policy on top; turn the one dial instead:

```csharp
new AnthropicClient { ApiKey = key, MaxRetries = 3 }; // default 2
```

The one thing it doesn't do is a **circuit breaker**. If a production app needs one, wrap your own
calls with `Microsoft.Extensions.Http.Resilience`, not a second retry loop.

**Wire `/api/chat`.** A Minimal API endpoint that takes a user message + session id, loads history
from `IDistributedCache`, calls `IClaudeService`, persists the new turn, and returns the reply.

> **`IChatClient` from `Microsoft.Extensions.AI`.** The official SDK also plugs into the
> provider-agnostic `IChatClient` abstraction — useful if you want to swap providers or use the
> broader Microsoft.Extensions.AI tooling. We use the native `AnthropicClient` directly today for
> full access to caching, tools, and streaming.

## Demos referenced here

- **First working call** · **Multi-turn with persisted history** · **Prompt-cache token counts**
  (show `CacheCreationInputTokens` then `CacheReadInputTokens`). [Scripts in `_instructor/demo-plan.md`.]

→ Continue to [**Lab 1**](04-lab-1-chat.md).
