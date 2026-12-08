---
order: 4000
icon: home
visibility: protected
---
# .NET AI with Claude

**A two-day, hands-on workshop for .NET developers who want to build with AI in earnest —
not just experiment with it.**

Over two days you'll go from driving **Claude Code** as a genuine daily coding partner to
shipping AI features inside a real ASP.NET Core application with the **Anthropic C# SDK**.
Everything is built around one evolving sample app — **BookTracker** — so every technique lands
in a codebase you already know, lab after lab, instead of a throwaway snippet.

- **Day 1 — [The Claude Code Track](<Day 1/index.md>).** Foundations and the CLI, steering Claude
  with CLAUDE.md / rules / skills / subagents / hooks, IDE + MCP integration, and a
  specification-first workflow across the SDLC.
- **Day 2 — [The Anthropic C# SDK Track](<Day 2/index.md>).** Chat, streaming and tool-using
  agents, retrieval-augmented generation, your own MCP server in C#, testing and CI/CD, and
  responsible-AI practices.

New here? Start with the **[Introduction](introduction.md)**, check the
**[Prerequisites](prerequisites.md)**, and meet **[BookTracker](booktracker.md)**, the app you'll
build on.

---

## Why AI and .NET/C# — and why now

For a long time the AI conversation happened almost entirely in Python. That era is over. The
models that matter are reached through **HTTP APIs and first-class SDKs**, and C# is an excellent
language for consuming them — which means .NET developers can build serious AI features *today*,
in the stack they already know, without switching ecosystems.

The fit is genuinely strong:

- **The runtime is built for this workload.** AI features are I/O-bound, streaming, and
  concurrent — exactly what `async`/`await`, `IAsyncEnumerable<T>`, and the modern .NET runtime do
  well. Streaming tokens to a client or fanning out tool calls is idiomatic C#, not a workaround.
- **Type safety turns a loose API into a real contract.** Tool definitions, structured outputs,
  and message shapes become records and strongly-typed calls. The compiler catches the mistakes
  that would otherwise surface as runtime surprises against a JSON blob.
- **The ecosystem is production-grade.** Dependency injection, configuration, `HttpClient`
  factories, resilience, health checks, and first-class testing are already in the
  box. AI becomes one more well-behaved service in an app you can observe, test, and operate.
- **It meets enterprises where they are.** A huge amount of the world's business logic already
  runs on .NET. Bringing AI *to* that code — behind the same auth, logging, and deployment
  pipelines — is far more practical than rebuilding it elsewhere.
- **The tooling caught up fast.** The official **Anthropic C# SDK**, the **Model Context Protocol
  C# SDK** (maintained with Microsoft), and **Microsoft.Extensions.AI** mean the paved road is
  real, not a set of hand-rolled HTTP calls.

That's the throughline of this workshop: **Day 1** makes you dramatically faster at writing .NET
with an AI partner, and **Day 2** shows you how to put AI *inside* your .NET applications — the two
halves of the same synergy.

---

## Your instructor

This workshop is created and delivered by **Chris "Woody" Woodruff** — a software developer and
architect with 25+ years in the industry and a Computer Science degree from Michigan State
University.

Woody is a **Microsoft MVP** (.NET and web development), an **AWS Community Builder**, and a member
of the **.NET Foundation Board**. He's the author of *Practical Network Programming Using C#* and
the forthcoming *Software Architecture Made Simple*, a frequent speaker at conferences worldwide,
and co-host of **The Breakpoint Show** podcast. His work centers on API design, software
architecture, and helping teams build systems that stay simple as they grow.

- **Web:** [woodruff.dev](https://woodruff.dev)
- **GitHub:** [github.com/cwoodruff](https://github.com/cwoodruff)
- **LinkedIn:** [in/chriswoodruff](https://www.linkedin.com/in/chriswoodruff/)

---

## Bring this workshop to your team

Interested in running **.NET AI with Claude** for your team or event? Get in touch — see the
**[Resources](resources.md)** page for all the ways to reach me, or email
**[cwoodruff@live.com](mailto:cwoodruff@live.com)**.

The workshop code lives in the
**[.NET AI with Claude Workshop Content](https://github.com/cwoodruff/dotnet-claude-workshop-content)**
repository.
