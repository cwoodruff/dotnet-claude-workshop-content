---
visibility: protected
label: Resources
icon: book
order: 2500
tags: [resources]
---

# Resources

> **Summary — what this page covers**
> The "send this to your team" page. Every link an attendee will want after the workshop ends —
> the workshop repo, official Anthropic resources, the C# SDKs, learning material, community,
> and how to reach Woody. Lean toward authoritative sources; cull anything that's outdated.

## The workshop

- **Workshop docs site:** [`dotnetclaude.com`](https://dotnetclaude.com)
- **BookTracker sample app:** [`github.com/cwoodruff/dotnet-claude-workshop-content`](https://github.com/cwoodruff/dotnet-claude-workshop-content)
- **Slides:** [`github.com/cwoodruff/dotnet-claude-workshop-content`](https://github.com/cwoodruff/dotnet-claude-workshop-content)
- **The `.claude/` artifacts** built in Day 1, Section 2 (skill folder, rules, hook, plugin
  manifest): see the repo `.claude/` directory and [Day 1 Lab 2](<Day 1/06-lab-2-steer.md>).

## Official Anthropic — the sources of truth

**The three blog posts that anchor the steering material in Day 1, Section 2:**

- **Steering Claude Code — CLAUDE.md, skills, hooks, rules, subagents & more** —
  [`claude.com/blog/steering-claude-code-skills-hooks-rules-subagents-and-more`](https://claude.com/blog/steering-claude-code-skills-hooks-rules-subagents-and-more)
- **Using CLAUDE.md files** —
  [`claude.com/blog/using-claude-md-files`](https://claude.com/blog/using-claude-md-files)
- **Lessons from building Claude Code — how we use skills** —
  [`claude.com/blog/lessons-from-building-claude-code-how-we-use-skills`](https://claude.com/blog/lessons-from-building-claude-code-how-we-use-skills)

**Documentation:**

- **Claude Code docs:** [`code.claude.com/docs`](https://code.claude.com/docs)
  - **Agent View and background sessions** (Day 1, Section 2): [`code.claude.com/docs/en/agent-view`](https://code.claude.com/docs/en/agent-view)
  - **`/goal`** (Day 1, Section 2): [`code.claude.com/docs/en/goal`](https://code.claude.com/docs/en/goal)
- **The .NET kit plugin** (Day 1, Lab 2 bonus): [`github.com/cwoodruff/dotnet-claude-code-kit`](https://github.com/cwoodruff/dotnet-claude-code-kit)
- **Anthropic API docs:** [`docs.anthropic.com`](https://docs.anthropic.com)
- **Model migration guides** (what changed in Day 2): [Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide) · [Sonnet 5.5](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide)
- **Claude Managed Agents** (build vs buy, Day 2 Section 2): [`platform.claude.com/docs/en/managed-agents/overview`](https://platform.claude.com/docs/en/managed-agents/overview)
- **Anthropic Console** (API keys, billing, usage): [`console.anthropic.com`](https://console.anthropic.com)
- **Pricing:** [`anthropic.com/pricing`](https://anthropic.com/pricing) — verify current rates

## C# / .NET packages

- **Anthropic (official C# SDK)** — `Anthropic` v13.x on
  [NuGet](https://www.nuget.org/packages/Anthropic)
- **ModelContextProtocol** — `ModelContextProtocol` v2.x (`2.4.0`) on
  [NuGet](https://www.nuget.org/packages/ModelContextProtocol)
- **Microsoft.Extensions.AI** — the `IChatClient` abstraction, covered briefly in Day 2 Section 1
- **.NET file-based apps** (the C# hooks are one): [learn.microsoft.com](https://learn.microsoft.com/dotnet/core/sdk/file-based-apps).
  Use `dotnet run --file app.cs` when a `.csproj` sits in the working directory; without `--file`,
  `dotnet run` runs that project instead.

## RAG / vector store

- **Qdrant** — [`qdrant.tech`](https://qdrant.tech) · [Docker image](https://hub.docker.com/r/qdrant/qdrant)
- **Ollama** (the free/local embedding path) — [`ollama.com`](https://ollama.com); model:
  [`nomic-embed-text`](https://ollama.com/library/nomic-embed-text)

## MCP

- **Model Context Protocol** — [`modelcontextprotocol.io`](https://modelcontextprotocol.io)
- **The C# SDK on GitHub** — [`github.com/modelcontextprotocol/csharp-sdk`](https://github.com/modelcontextprotocol/csharp-sdk)
- **MCP ecosystem / server directories** — the official [MCP Registry](https://registry.modelcontextprotocol.io)
  and the reference servers at [`github.com/modelcontextprotocol/servers`](https://github.com/modelcontextprotocol/servers)

## Contact & follow-up

- **Woody — Intelligently.dev:** [`intelligently.dev`](https://intelligently.dev)
- **Email:** [cwoodruff@live.com](mailto:cwoodruff@live.com)
- **LinkedIn:** [`linkedin.com/in/chriswoodruff`](https://www.linkedin.com/in/chriswoodruff/) · **Blog:** [`woodruff.dev`](https://woodruff.dev)
- **Workshop feedback / questions:** the meeting chat during the workshop, or the email above afterwards

## Related reading

- **MADR (Markdown Architectural Decision Records)** — used in Day 1, Section 4:
  [`adr.github.io`](https://adr.github.io)
- **TestContainers for .NET** — [`dotnet.testcontainers.org`](https://dotnet.testcontainers.org)
- **Microsoft.Extensions.Http.Resilience** (circuit breakers and other policies the SDK doesn't do) —
  [learn.microsoft.com](https://learn.microsoft.com/dotnet/core/resilience/http-resilience)

## Other workshops & talks

[List any companion talks, recorded sessions, or upcoming workshops you offer through
Intelligently.dev. Honest soft sell — attendees who liked this one will look here.]
