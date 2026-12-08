# Instructor Onboarding

> **This folder is instructor-only.** The leading underscore (`_instructor`) tells Retype to
> ignore it at build time, so nothing here publishes to the site. To publish or gate it instead,
> rename the folder and set `visibility: protected` in the page frontmatter.

> **Summary — what this page covers**
> The get-up-to-speed path for someone teaching this workshop for the first time. It gives a
> recommended prep order, the essential background reading/watching, and a section-by-section
> map of the resources that back each part of the two days. Work top to bottom; budget about a
> day for the "Start here" set and a day to walk both tracks with BookTracker open.

Everything an attendee sees lives on **[dotnetclaude.com](https://dotnetclaude.com)** (password-gated).
Everything an instructor needs to *run* the room lives in the two `_instructor/` folders:
the **[Day 1 demo plan](<../Day 1/_instructor/demo-plan.md>)** / **[timing guide](<../Day 1/_instructor/timing-guide.md>)**
and the **[Day 2 demo plan](<../Day 2/_instructor/demo-plan.md>)** / **[timing guide](<../Day 2/_instructor/timing-guide.md>)**.
Read those before your first delivery — they are the delivery script (exact prompts, setup,
recovery, and timings). This page is the *background* that makes those scripts make sense.

Legend: 📖 read · 🎥 watch.

---

## Start here — before any section (≈ half a day)

Build the mental model the whole workshop rests on: how Claude Code behaves, and the Day 1
spine — **"where does an instruction belong?"** judged by when it loads, how it survives
compaction, what it costs in context, and how much authority it carries.

- 🎥 [Mastering Claude Code in 30 minutes](https://www.youtube.com/watch?v=6eBSHbLKuN0) — Boris Cherny (Anthropic). The fastest way to see the tool driven well.
- 🎥 [Claude Code in Action](https://anthropic.skilljar.com/claude-code-in-action) — Anthropic's free hands-on course. Do it with BookTracker open.
- 📖 [Best practices for Claude Code](https://www.anthropic.com/engineering/claude-code-best-practices) — the constraint everything follows from: context fills fast, performance degrades as it fills.
- 📖 [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — why every steering decision in Day 1 matters.
- 📖 The **[Resources page](<../resources.md>)** and both `_instructor/` demo plans + timing guides (linked above).

Then clone BookTracker and walk both tracks yourself, checkpoint by checkpoint, following the
**[Lab Workbook](<../labs-instructions/00-c0-setup-and-explore.md>)** (C0 → C10). Don't teach a
lab you haven't personally run from its starting checkpoint.

---

## Day 1 — Claude Code track

### Section 1 · Foundations
*CLI/REPL, tokens & context window, turns, grounding, install/auth, permission model, first CLAUDE.md, exploring an unfamiliar .NET codebase.*

- 📖 [Claude Code docs home](https://code.claude.com/docs) — install, auth, CLI/REPL, permissions.
- 📖 [How Claude Code works in large codebases](https://claude.com/blog/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start) — mirrors the "explore an unfamiliar codebase" exercise.
- 📖 [Context windows](https://docs.anthropic.com/en/docs/build-with-claude/context-windows) — the tokens/turns/grounding model.

### Section 2 · Steering — the heart of Day 1
*The "where does an instruction belong?" decision; CLAUDE.md done right; the Rules feature; skills as folders; subagents as markdown; hooks as the real guardrail; packaging as a plugin.*

- 📖 [Steering Claude Code — skills, hooks, rules, subagents & more](https://claude.com/blog/steering-claude-code-skills-hooks-rules-subagents-and-more) — the anchor post; know it cold.
- 📖 [Using CLAUDE.md files](https://claude.com/blog/using-claude-md-files).
- 📖 [Lessons from building Claude Code — how we use skills](https://claude.com/blog/lessons-from-building-claude-code-how-we-use-skills).
- 📖 [Agent View](https://code.claude.com/docs/en/agent-view) and [`/goal`](https://code.claude.com/docs/en/goal) — Demo D5. Then run `claude --help` and `claude agents --help` on the build you'll teach: permission mode names and the Shift+Tab order change between releases.
- 📖 [The .NET kit plugin](https://github.com/cwoodruff/dotnet-claude-code-kit) — install it once before teaching; Section 4 runs its `/dotnet-review`.
- 📖 [.NET file-based apps](https://learn.microsoft.com/dotnet/core/sdk/file-based-apps) — how the C# hooks run, and why `--file` matters in a folder with a `.csproj`.
- Pair with the **[Steering Reference Card](<../Day 1/11-steering-reference-card.md>)** — the one-page decision table attendees keep.

### Section 3 · IDE integration + MCP
*Run the same agent in VS Code and JetBrains (Rider/IntelliJ); manage sessions across surfaces; MCP architecture; drive the GitHub MCP server live.*

- 📖 [Model Context Protocol — introduction](https://modelcontextprotocol.io) — the "USB-C port for AI" model (host/client/server; tools/resources/prompts). This is the conceptual seed for Day 2 Section 4.
- 📖 IDE + MCP setup in the [Claude Code docs](https://code.claude.com/docs) — running across surfaces and `claude mcp add`.

### Section 4 · AI in the SDLC
*Spec-first build, refactor at scale with approval gates, test generation and fixing, debugging from stack traces — the capstone lab.*

- 📖 [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) — workflows vs. agents; frames the spec-first, approval-gated workflow.
- 📖 [MADR — Markdown Architectural Decision Records](https://adr.github.io) — the spec/decision-record format used here.

---

## Day 2 — Anthropic C# SDK track

### Section 1 · SDK fundamentals
*Official Anthropic NuGet package, single/multi-turn calls, `ClaudeService`, conversation history, prompt caching, built-in SDK retries.*

- 📖 [Anthropic official C# SDK on NuGet](https://www.nuget.org/packages/Anthropic) — the exact package the labs use (v13.x).
- 📖 [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) — **read carefully.** Know the real minimum cacheable prefix: 512 tokens on Opus 5.5 and Sonnet 5.5 (older models needed 1,024 to 4,096). Below the minimum, caching silently does nothing (`CacheCreationInputTokens` stays 0).

### Section 2 · Streaming, tool use, thinking and effort
*Token-by-token streaming to the client; letting Claude call your C# functions; thinking and effort; the multi-tool agent loop.*

- 📖 [Streaming messages](https://platform.claude.com/docs/en/build-with-claude/streaming) — the SSE event sequence behind the streaming endpoint.
- 📖 [Tool use](https://docs.anthropic.com/en/docs/build-with-claude/tool-use) + the [Anthropic cookbook agent patterns](https://github.com/anthropics/anthropic-cookbook/tree/main/patterns/agents) — the agent-loop reference implementation.
- 📖 [Extended thinking](https://docs.anthropic.com/en/docs/build-with-claude/extended-thinking), then the migration guides for [Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide) and [Sonnet 5.5](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide): thinking is on, effort is the dial, forced tool use is rejected.

### Section 3 · RAG pipelines
*Ingest and chunk, generate embeddings, store/query vectors in Qdrant, retrieve by cosine similarity, inject context. Thesis: quality is determined by chunking, not the LLM.*

- 📖 [Qdrant docs](https://qdrant.tech) — vectors, cosine similarity, and the gRPC-on-6334 detail (map **both** 6333 and 6334).
- 📖 [Ollama `nomic-embed-text`](https://ollama.com/library/nomic-embed-text) — the free/local embedding path (768-dim).
- 📖 [Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — supports the "chunking, not the model" thesis.

### Section 4 · Build an MCP server in C#
*Yesterday they used the GitHub MCP server; today they build their own in C# over the BookTracker `DbContext` and services, then connect it to Claude Code.*

- 📖 [MCP — build a server](https://modelcontextprotocol.io/docs/develop/build-server) and [official C# SDK](https://github.com/modelcontextprotocol/csharp-sdk). Note **both** `ModelContextProtocol` **and** `ModelContextProtocol.AspNetCore` (the latter provides `WithHttpTransport()` / `MapMcp()` for Streamable HTTP).
- 📖 [.NET Blog — Build an MCP server in C#](https://devblogs.microsoft.com/dotnet/build-a-model-context-protocol-mcp-server-in-csharp/) — a .NET-native walkthrough.

### Section 5 · AI testing + CI/CD
*Generate xUnit suites and edge cases; real-dependency integration tests with TestContainers; run Claude headless in GitHub Actions for AI code review and release notes. Carries the Day 1 steering touchpoint (CI review as a reusable skill).*

- 📖 [TestContainers for .NET](https://dotnet.testcontainers.org) — the real-dependency integration tests.
- 📖 Headless Claude Code in the [docs](https://code.claude.com/docs) plus the `anthropics/claude-code-action` GitHub Action — the CI review path the lab recommends.

### Section 6 · Responsible AI
*Defend against prompt injection, control token budgets, protect data privacy, mitigate hallucination, stand up governance. The Day 1 "guardrails must be deterministic" principle pays off here via managed settings.*

- 📖 [Claude Code security docs](https://code.claude.com/docs/en/security) — the permission system and managed-settings enforcement.
- 📖 [Mitigating prompt injection](https://www.anthropic.com/research/prompt-injection-defenses) — grounds the prompt-injection demo and the three defenses.

---

## Keeping this page current

- Verify model names, IDs, and pricing against **[anthropic.com/pricing](https://anthropic.com/pricing)** and the [models overview](https://docs.anthropic.com) before each cohort — these move.
- When a section's content changes, update its resource block here so onboarding never drifts from what's taught.
- Links were last verified **July 2026**.
