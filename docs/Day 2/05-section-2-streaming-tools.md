---
label: "Section 2 · Streaming & Tools"
icon: broadcast
order: 1650
tags: [day-2]
---

# Section 2 — Streaming, Tool Calling, Thinking & Effort

> **Summary — what this page covers**
> Three capabilities that turn a chat call into an agent: streaming responses to the client
> token-by-token, letting Claude call your C# functions (tool calling) to act on real data, and
> using effort to control how much Claude thinks. Attendees build a streaming endpoint and a
> multi-tool agent loop. Pair with **Lab 2**.

**10:45 AM – 12:00 PM · 75 min** — 40 min lecture/demo + 35 min lab

## Learning objectives

- Stream responses with Server-Sent Events (SSE) from ASP.NET Core
- Define **tools** (functions) Claude can call, with typed inputs
- Implement the **agent loop**: model → tool call → tool result → model → … → end turn
- Wire tools to real BookTracker services/data
- Use **effort** to control thinking and know its cost trade-offs

## Content

### Block 2A — Streaming chat with Server-Sent Events (≈25 min)

**Why streaming matters.** A non-streaming chat call sits silent for seconds, then dumps the whole
answer. Streaming surfaces tokens *as they're generated*, so the UI feels responsive — the perceived
latency drops even though total time is the same.

**SSE in ASP.NET Core.** The SDK's `CreateStreaming` returns an `IAsyncEnumerable` of stream events;
you pick out the text deltas and write each one to the response as a `data:` frame:

```csharp
using Anthropic.Models.Messages;

// In StreamingService: surface Claude's text deltas as IAsyncEnumerable<string>
public async IAsyncEnumerable<string> StreamAsync(string prompt,
    [EnumeratorCancellation] CancellationToken ct)
{
    var parameters = new MessageCreateParams {
        Model = Model.ClaudeOpus5_5,
        MaxTokens = 4096,
        Messages = [new UserMessageParam(prompt)],
    };
    await foreach (var ev in client.Messages.CreateStreaming(parameters, ct))
        if (ev.TryPickContentBlockDelta(out var delta) && delta.Delta.TryPickText(out var text))
            yield return text.Text;
}
```

```csharp
// In the Minimal API endpoint: write SSE frames and flush per chunk
app.MapGet("/api/chat/stream", async (string q, StreamingService svc, HttpResponse res, CancellationToken ct) =>
{
    res.Headers.ContentType = "text/event-stream";
    await foreach (var chunk in svc.StreamAsync(q, ct))
    {
        await res.WriteAsync($"data: {chunk}\n\n", ct);
        await res.Body.FlushAsync(ct);   // flush so the client sees tokens immediately
    }
});
```

Consume it with `curl -N` or a browser `EventSource` so attendees watch tokens arrive live.

### Block 2B — Tool calling & the agent loop (multi-step workflows) (≈30 min)

**Define a tool** — name, description, and a JSON input schema. **The description is what makes the
tool reliable**: design it like a skill description (say *when* to use it, not just what it does).

```csharp
using System.Text.Json;
using Anthropic.Models.Messages;

var findBook = new Tool {
    Name = "find_book",
    Description = "Look up a book in BookTracker by title. Use when the user names a specific book.",
    InputSchema = new() {
        Properties = new Dictionary<string, JsonElement> {
            ["title"] = JsonSerializer.SerializeToElement(new { type = "string", description = "Book title" }),
        },
        Required = ["title"],
    },
};
```

**Structured outputs.** When you need JSON back, don't parse the reply and retry when it fails, and
don't force a tool call to get structure (the next box explains why that returns 400). Give the
request a JSON schema and the reply matches it; for tool inputs, set `Strict = true` on the tool:

```csharp
OutputConfig = new OutputConfig
{
    Format = new JsonOutputFormat { Schema = bookSummarySchema },   // IReadOnlyDictionary<string, JsonElement>
},
```

**The agent loop** — the reusable pattern for *multi-step AI workflows*: Claude requests a tool →
you execute the C# method → you return a `tool_result` → Claude continues, possibly calling more
tools, until `StopReason` is `EndTurn`. Implement it as a **loop**, not a single call. In Lab 2 you
write it by hand first, then hand it to the SDK's **tool runner** (`BetaToolRunner`, still in the
beta namespace in SDK 13.x), which does call → execute → feed back → repeat for you:

```csharp
var runner = client.Beta.Messages.ToolRunner(betaParams, runnableTools, thread: false, maxIterations: 5);
await foreach (var message in runner)
    last = message;   // the last message is the answer
```

Wire each tool to a **real BookTracker service** (find a book, update reading progress) so the agent
acts on the actual database. **Guard the loop:** cap max iterations and handle per-tool-call errors
(return a `tool_result` with `is_error` rather than throwing).

> **Two requests that return 400 on the workshop models.** Both show up in older blog posts and
> samples, so expect someone in the room to try them.
>
> - **Forced tool use.** `tool_choice` set to `any` or to a named tool is rejected on Opus 5.5 and
>   Sonnet 5.5. Leave `tool_choice` on `auto`, say in the prompt when the tool applies, and use
>   strict tool use when you need the input to match the schema.
> - **Turning thinking off.** `thinking: disabled` and a manual `budget_tokens` are rejected. On
>   Opus 5.5 thinking is always on and effort is the only dial. Sonnet 5.5 also accepts
>   `between_tools`, its lowest thinking setting.

### Block 2C — Thinking and effort (≈8 min)

On the workshop models you do not turn thinking on. **Opus 5.5 always thinks**, and Sonnet 5.5
thinks by default. Claude decides how much, and the reasoning comes back as thinking blocks ahead
of the answer. What you control is **effort**:

```csharp
OutputConfig = new OutputConfig { Effort = Effort.Low },   // Low, Medium, High, Xhigh, Max
// Thinking = new ThinkingConfigAdaptive(),                // already the default; you can leave it out
```

Three things follow from thinking being on:

- **`MaxTokens` covers thinking plus the reply**, and thinking tokens bill as output. That is why
  BookTracker sets 4096 and not 1024.
- **Thinking blocks go back unchanged in a tool loop.** When you echo the assistant turn with your
  tool results, include every thinking block with its signature, in order. Leave one out and the
  API can reject the next call. The loop you write in Lab 2 does this.
- **Read replies by block type.** The first content block may be a thinking block, so pick out the
  text blocks rather than indexing into `Content`.

Opus 5.5 defaults to medium effort and Sonnet 5.5 to high. Section 6 comes back to effort as a cost
dial.

**Build vs buy: Claude Managed Agents.** You build the loop twice in Lab 2. Anthropic also runs it
for you: Claude Managed Agents (public beta, checked 2026-11-27) hosts the agent harness, a sandbox,
sessions and memory, on the Claude API, Claude Platform on AWS and Claude Models on Google Cloud.
It bills tokens at normal rates plus session runtime. Because sessions are stored server-side it is
not eligible for zero data retention unless you self-host it, and it is not HIPAA eligible either
way. Keep your own loop when
the agent is part of your app and the data path is yours; use the managed one for long-running or
scheduled work that needs a sandbox. See the
[overview](https://platform.claude.com/docs/en/managed-agents/overview).

> **Tie-in to Day 1:** this is the same host/tool idea as MCP — here you implement tools
> **in-process**; in [Section 4](09-section-4-mcp.md) you expose them over MCP so *any* host
> (including Claude Code) can call them.

## Demos referenced here

- **Live streaming endpoint** (tokens arriving via `curl -N`) · **A 2+ tool agent run** visible in
  logs before the final answer. [Scripts in `_instructor/`.]

→ Continue to [**Lab 2**](06-lab-2-agent.md).
