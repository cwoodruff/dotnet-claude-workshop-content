---
visibility: protected
label: Prerequisites
icon: checklist
order: 2800
tags: [prerequisites]
---

# Prerequisites

> **Summary — what this page covers**
> The one page to read **a week before** the workshop. It explains the access story (which is
> different for each day — the #1 thing attendees get wrong), lists the machine prerequisites,
> covers the BookTracker clone, and points out the **free/local path** so no one is blocked on
> an OpenAI key for Day 2. If everything on this page is true on the morning of December 8, you're
> ready.

> **Read this carefully — the two days have different access requirements.**

## Access — and the trap to avoid

Day 1 and Day 2 don't use the same thing. A Claude.ai Pro or Max subscription powers Claude Code
on Day 1. Day 2 calls the API, which always needs an **API key** from the
[Anthropic Console](https://console.anthropic.com). **Max and Team plans include monthly API credits**
(Max 5x $100, Max 20x $200, Team up to $500 pooled) that you link to a Console organization; Pro and
Free plans don't, so on those Day 2 is pay-as-you-go. Expect a few dollars of usage.

| Day | What you need | Cost |
|---|---|---|
| **Day 1** — Claude Code | **Claude Pro** (minimum) or Max | $20/mo (Pro) · $100–$200/mo (Max) |
| **Day 2** — Anthropic API | An **API key** from the Anthropic Console | Max/Team monthly API credit, or pay-as-you-go (a few dollars) |

> Claude Code is **not** available on the Claude Free plan. If you only have Free today, upgrade
> to Pro before Day 1.

### Day 2: a fully free/local path for embeddings

Day 2's RAG section uses an embedding service. The default path uses an OpenAI embedding key,
but a fully **free/local alternative** is built into the labs: **Ollama + `nomic-embed-text`**
(768-dim) behind the same `EmbeddingService` interface. No OpenAI key required. See
[Day 2 → Before You Begin](<Day 2/01-before-you-begin.md>) for the Ollama setup.

## Machine prerequisites

- [ ] **.NET 10 SDK** — `dotnet --version` should report 10.x
- [ ] **Git**
- [ ] **VS Code** (used Day 1, Section 3) — or **JetBrains Rider/IntelliJ** with the Claude Code plugin
- [ ] **Docker Desktop, running** — Day 2 needs it for Qdrant (RAG) and TestContainers (CI tests). Pull `qdrant/qdrant` during Day 2's morning if you haven't already.
- [ ] *(Optional, free path)* **Ollama** installed with `nomic-embed-text` pulled — only if you don't want to use an OpenAI key on Day 2

## Install & authenticate Claude Code (Day 1)

The native installer needs nothing else: no Node.js, and on Windows no WSL2. The workshop's hooks
are C# files run with `dotnet run`, so they work the same on every OS.

```bash
# macOS, Linux
curl -fsSL https://claude.ai/install.sh | bash -s stable
```

On Linux, read the last lines of the installer's output. If it says `~/.local/bin` is not in your
`PATH`, run the `echo 'export PATH=...'` line it prints before you try `claude --version`.

```powershell
# Windows (PowerShell)
& ([scriptblock]::Create((irm https://claude.ai/install.ps1))) stable
```

**Use the stable channel.** The `stable` argument installs Claude Code's stable release and keeps
updates on that channel instead of the newest build. On December 8 that's **2.1.332**, the version every
lab and demo was tested on. Already installed a newer build? `claude install stable` moves you to stable.

Homebrew and WinGet packages also exist; see the [setup page](https://code.claude.com/docs/en/setup).
Then, in any terminal:

```bash
claude --version        # verify: 2.1.332 on December 8 (the stable build)
claude                  # browser OAuth (Claude.ai subscription), recommended
# or set ANTHROPIC_API_KEY for API-based auth
```

## Get your Anthropic API key (Day 2)

1. Sign in at [console.anthropic.com](https://console.anthropic.com).
2. **On Max or Team:** link this Console organization to your plan first (claude.ai **Settings →
   Billing → API credits → Link organization**) so the monthly credit lands here. **On Pro or Free:**
   add a payment method.
3. Create an API key in that organization.
4. Store the key in user-secrets (don't commit it):

```bash
# Done in the BookTracker.Api project on Day 2
dotnet user-secrets init --project BookTracker.Api
dotnet user-secrets set "Anthropic:ApiKey" "sk-ant-..." --project BookTracker.Api
```

## Clone BookTracker

The app ships as checkpoint folders under `src/` (`c0` … `c10`). **Day 1 starts at `c0`** — clone
the repo and build the starter; each lab `cd`s into the checkpoint it starts from.

```bash
git clone https://github.com/cwoodruff/dotnet-claude-workshop-content
cd dotnet-claude-workshop-content/src/c0/BookTracker   # Day 1 starter checkpoint
dotnet build                                           # confirm the solution compiles
```

See [BookTracker](booktracker.md) for the solution layout, and your day's *Before You Begin* for
the exact morning-of steps:
[Day 1](<Day 1/01-before-you-begin.md>) · [Day 2](<Day 2/01-before-you-begin.md>).

## A quick cost note

Day 2 API usage for the workshop is a few dollars, inside a Max or Team plan's monthly API credit.
The Models & Cost
Reference on Day 2 explains the levers — prompt caching, Sonnet 5.5 for mechanical work, batch
processing — that keep ongoing usage cheap.

## If something doesn't install

See [Troubleshooting](troubleshooting.md) before flagging it on the morning — most of the install
issues people hit (`claude` not found, a hook that doesn't fire, API 401) have one-line fixes there.
