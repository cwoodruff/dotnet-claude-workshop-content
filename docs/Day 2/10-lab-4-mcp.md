---
label: "Lab 4 · MCP Server"
icon: beaker
order: 1300
tags: [day-2, lab]
---

# Lab 4 — Build the BookTracker MCP Server

> **Summary — what this page covers**
> Attendees create `BookTracker.Mcp` with 3+ typed tools wired to real services, then connect it
> to Claude Code and invoke a tool live — committed. This is the moment Day 1 and Day 2 join up.

**Duration: 30 min · Deliverable: `BookTracker.Mcp` with 3+ tools connected to Claude Code — committed**

> 🏁 **Starting point:** work from the **`src/c7/BookTracker`** checkpoint (the state after the previous lab). Your deliverable matches the **`src/c8/BookTracker`** reference snapshot; `cd` into `src/c7/BookTracker` to pick up here if you fell behind.

> 📓 **Step-by-step build instructions:** follow the **[Lab Workbook → C8: MCP Server](../labs-instructions/08-c8-mcp-server.md)** for the exact commands, file targets, and the checkpoint to reach.

## Part A — Scaffold the server (≈10 min)

Create the `BookTracker.Mcp` project, add the packages, and configure the host with **Streamable
HTTP** transport. Reference the Core/Data projects and register the services/`DbContext` your tools
will use.

```bash
dotnet add BookTracker.Mcp package ModelContextProtocol --version 2.4.0
dotnet add BookTracker.Mcp package ModelContextProtocol.AspNetCore --version 2.4.0   # provides WithHttpTransport() + MapMcp()
```

```csharp
builder.Services.AddMcpServer().WithHttpTransport().WithToolsFromAssembly();
// + AddDbContext / register BookTracker services
app.MapMcp();
```

> Run this server on its **own port** (e.g. `5100`) — `BookTracker.Api` already uses `5255`. Set it
> via `launchSettings.json` or `--urls http://localhost:5100`.

## Part B — Define 3+ tools (≈10 min)

Define **3+ typed tools** — e.g. `search_books`, `get_reading_progress`, `add_book` — each as an
attributed method that takes typed parameters and injects a real BookTracker service. Write a strong,
trigger-style **description** on each (this is what makes the model call them reliably). Reuse
existing services; don't reimplement query logic.

Make `add_book` the **write tool that asks first**. Before it writes, it returns an input-required
result (a multi round-trip request, MRTR, in MCP C# SDK 2.x) that asks the client to show the user a
yes/no; the client calls the tool again with the answer, and only a yes writes. Decline, cancel, or a
client that can't ask: nothing is written, and the audit log records which. The code is in the
[C8 workbook](../labs-instructions/08-c8-mcp-server.md).

## Part C — Connect to Claude Code (≈10 min)

Register the running server with Claude Code, confirm it's connected, and invoke a tool:

```bash
claude mcp add --transport http booktracker http://localhost:5100   # the MCP server's own port
claude mcp list                      # should show: booktracker - connected
```

Then ask Claude Code something like *"Search BookTracker for books about space"* and watch your
`search_books` tool execute against the real database. Then *"Add a book called Test Book by author
1, 200 pages"*: Claude Code should ask you to confirm before `add_book` writes.

## Checkpoint

- [ ] `BookTracker.Mcp` builds and runs
- [ ] 3+ tools defined with typed schemas and clear descriptions
- [ ] Tools call real BookTracker services
- [ ] Claude Code lists and successfully invokes a tool
- [ ] `add_book` asks before it writes; declining leaves the database unchanged
- [ ] Committed to your fork

## Bonus — Production MCP Deployment

No time pressure. Take the server toward production: **containerize** it (Dockerfile), add
**authentication** (require a token) and **audit logging** (one entry per tool call), and write a
short **deployment path** doc — how a teammate would run it and point Claude Code at it.
