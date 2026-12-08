---
label: "Lab 2 · Agent"
icon: beaker
order: 1580
tags: [day-2, lab]
---

# Lab 2 — Streaming & Tool-Calling Agent

> **Summary — what this page covers**
> Attendees add a streaming endpoint and a multi-tool agent to BookTracker — committed. The agent
> calls real C# functions against the database before producing its final answer. Keep steps exact.

**Duration: 35 min, plus 10 min for Part C (moved from Block 2C) · Deliverable: streaming endpoint +
multi-tool agent, written by hand and then on the SDK's tool runner — committed**

> 🏁 **Starting point:** work from the **`src/c5/BookTracker`** checkpoint (the state after the previous lab). Your deliverable matches the **`src/c6/BookTracker`** reference snapshot; `cd` into `src/c5/BookTracker` to pick up here if you fell behind.

> 📓 **Step-by-step build instructions:** follow the **[Lab Workbook → C6: Streaming + Agent](../labs-instructions/06-c6-streaming-agent.md)** for the exact commands, file targets, and the checkpoint to reach.

## Part A — Streaming endpoint (≈15 min)

Implement SSE streaming so tokens appear one at a time. Use `client.Messages.CreateStreaming`,
surface the text deltas as `IAsyncEnumerable<string>` from a `StreamingService`, and write each as a
`data:` frame, flushing per chunk (see [Section 2](05-section-2-streaming-tools.md)). Verify with:

```bash
curl -N http://localhost:5255/api/chat/stream?q=hello
# Tokens should appear one at a time, not all at once at the end
```

## Part B — Tool-calling agent (≈20 min)

Define **2+ tools** wired to real BookTracker services (e.g. `find_book`, `update_reading_progress`),
each with a clear, trigger-style description. Write the loop **by hand**: call the API, run the tools
it asks for, send the results back with the assistant turn (thinking blocks included, unchanged),
and repeat until `StopReason` is not `tool_use`. Cap iterations and return `is_error` tool results
on failure. Verify multiple tool calls fire:

```bash
# Ask something that needs two lookups, e.g.:
#   "Find Dune and mark it as completed"
# Should see 2+ tool calls in the logs before the final response
```

## Part C — Same agent, on the tool runner (≈10 min)

Now hand the loop to the SDK, keeping yours. The SDK's **tool runner** (`client.Beta.Messages.ToolRunner`, still in the
beta namespace in SDK 13.x) sends the request, runs the tools the model asks for, sends the results
back and stops when the model answers. Add a second `IAgentService`,
`ToolRunnerAgentService`, next to your `AgentService`, that wraps each tool as a `BetaRunnableTool` and lets the runner drive:

```csharp
var runner = _client.Beta.Messages.ToolRunner(
    new MessageCreateParams { Model = ..., MaxTokens = ..., System = ..., Messages = [new BetaUserMessageParam(message)] },
    runnableTools,
    thread: false,       // send the whole history each turn, like your loop
    maxIterations: 5);   // the same guard you wrote by hand

await foreach (var response in runner.WithCancellation(ct)) { last = response; }
```

Keep both guards visible: `maxIterations` caps the loop, and each tool's `Run` catches exceptions
and throws `BetaToolError`, which goes back to the model as an `is_error` result. Switch with one
setting and ask the same question again:

```bash
Anthropic__UseToolRunner=true dotnet run --project BookTracker.Api
```

The point to notice: the thinking blocks your loop had to copy back by hand, signature and all,
the runner sends back on its own. `ToolRunnerAgentServiceTests` in the checkpoint proves it with a
scripted response.

## Checkpoint

- [ ] Streaming endpoint emits tokens incrementally
- [ ] Agent makes 2+ tool calls before its final response, with the hand-written loop and with
      `Anthropic:UseToolRunner=true`
- [ ] Tools read/write real BookTracker data
- [ ] Committed to your fork

## Bonus — The Streaming Agent

No time pressure. Combine both halves into **one endpoint**: run the tool-calling agent loop, then
**stream the final answer** token-by-token after the last tool call completes — the agent acts on
real data *and* feels responsive.

Two things to plan for on the workshop models:

- **The stream opens with thinking.** There is a pause before the first text token, and nothing
  arrives while the tools run. Send your own status event (for example `event: status`) at the start
  of each tool call so the page is not blank.
- **Tool turns still need their thinking blocks.** Keep the full content of every tool-use turn,
  thinking blocks included, and pass it back unchanged with the tool results. Only the final turn
  is streamed to the client, and there you forward the text deltas and skip the rest.
