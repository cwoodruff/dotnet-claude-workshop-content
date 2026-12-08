---
label: Before You Begin
icon: checklist
order: 1930
tags: [day-1]
---

# Before You Begin

> **Summary — what this page covers**
> The pre-flight page. It states clearly that **Claude Code requires a paid plan** (Pro
> minimum — it is NOT on the Free tier), explains which access path to pick and why, and gives
> the machine prerequisites, install/auth steps, and the BookTracker clone. Everything here must
> be done **before 9:00 AM** so Section 1 starts with everyone ready.

Work through this page **before the workshop starts**. It takes 15–20 minutes if your machine is
clean. I'm in the session to help with install problems (ask in the meeting chat), but plan to arrive with the
[readiness check](#youre-ready-when) already green — we open Section 1 by writing code, not by
installing tools.

## Plan & access requirements

> Claude Code is **not** available on the Claude Free plan. Every Day 1 lab needs paid access.
> Plan for at least Claude Pro.

| Access path | Cost | Notes |
|---|---|---|
| Claude Pro | ~$20/month | Minimum paid tier for Claude Code. **Recommended for participants.** Plenty for a full workshop day. |
| Claude Max | $100 or $200/month | Higher usage limits for heavy, all-day use. Choose this if you already hit Pro limits regularly. |
| Anthropic API key (Console) | Pay-as-you-go | Console billing. Max and Team plans include a monthly API credit for it; Pro doesn't. This is the **Day 2** path; you can use it today too. |

**What "Free" does and doesn't cover.** The Claude Free plan covers Claude.ai — web chat,
Projects, and Artifacts — but it does **not** include Claude Code. There is no free tier for the
agent you'll run today, so a Pro (or Max) subscription, or an API key, is required.

**One usage pool, one clock.** Your subscription usage is a **shared pool** across Claude.ai chat,
Claude Code, and the desktop apps, measured on a **rolling 5-hour window**. Practically: heavy
web-chat use earlier in the day can eat into the budget you have for Claude Code during the labs.
For the smoothest day, keep casual chatting light until the labs are done.

**Which should I pick for today?** If you're new, **Claude Pro with browser sign-in is the
recommended path** — it's the simplest to set up and comfortably covers the day. Reach for Max
only if you're a heavy all-day user, and use an API key only if you prefer pay-as-you-go or want
to warm up the Day 2 workflow early.

## Machine prerequisites

Claude Code installs with a native installer and drives your real toolchain, so you need a working
.NET + Git environment. That's it: no Node.js, and on Windows no WSL2.

- [ ] **.NET 10 SDK** — BookTracker is an ASP.NET Core 10 app. Verify with `dotnet --version`.
- [ ] **Git** — for cloning BookTracker and committing each lab's deliverable. Verify with `git --version`.
- [ ] **VS Code** — used in Section 3 for IDE integration.

> **Windows:** use PowerShell or Windows Terminal; everything in the workshop runs natively. The
> hooks you write in Section 2 are C# files run with `dotnet run`, so they need only the .NET SDK.

## Install & authenticate Claude Code

```bash
# macOS, Linux
curl -fsSL https://claude.ai/install.sh | bash -s stable
```

```powershell
# Windows (PowerShell)
& ([scriptblock]::Create((irm https://claude.ai/install.ps1))) stable
```

**Use the stable channel.** The `stable` argument installs Claude Code's stable release and keeps
updates on that channel instead of the newest build. On December 8 that's **2.1.332**, the version every
lab and demo was tested on. Already installed a newer build? `claude install stable` moves you to stable.

Homebrew and WinGet packages also exist; see the [setup page](https://code.claude.com/docs/en/setup).
Then:

```bash
claude --version          # verify: 2.1.332 on December 8 (the stable build)
claude                    # start Claude Code; first run prompts you to authenticate
```

**Two ways to authenticate** — pick one:

- **Browser sign-in (recommended today).** Running `claude` opens your browser for OAuth; sign in
  with your Claude.ai **Pro/Max subscription**. No keys to manage, and it's the fastest path for
  the labs.
- **API key.** Export a Console key instead — this is **pay-as-you-go and billed separately** from
  any subscription, and it's the path you'll use on Day 2:

  ```bash
  export ANTHROPIC_API_KEY=sk-ant-...
  ```

**Smoke test.** Confirm the agent actually answers before the session starts:

```bash
claude "What is today's date?"
```

If you get a coherent reply, you're authenticated and ready.

## Clone BookTracker

BookTracker is the ASP.NET Core sample app every lab builds on. The workshop repo ships **eleven
frozen checkpoint folders** under `src/` — `c0` through `c10` — each a complete, independently
buildable snapshot of the app representing its expected state **after** that lab. There's **no git
branch juggling**: you `cd` into the folder a lab starts from, and if you ever fall behind you can
skip ahead by opening a later one.

**Day 1 starts at `c0`** — the deliberately imperfect starter (a Books + Authors API with the
teaching gaps you'll discover in Lab 1). Clone the repo and build `c0` now, so a slow first build
doesn't cost you lab time later:

```bash
git clone https://github.com/cwoodruff/dotnet-claude-workshop-content
cd dotnet-claude-workshop-content/src/c0/BookTracker   # the Day 1 starter checkpoint
dotnet build                                           # confirm it compiles
```

> **The Day 1 checkpoints at a glance:** `c0` starter → `c1` adds your `CLAUDE.md` (Lab 1) → `c2`
> adds the `.claude/` steering kit + Reviews (Lab 2) → `c3` adds MCP (Lab 3) → `c4` adds Reading
> Progress from a spec (Lab 4). **Each lab starts from the previous checkpoint folder** — Lab 1 works
> in `c0`, Lab 2 in `c1`, Lab 3 in `c2`, Lab 4 in `c3` — and the matching `src/cN/BookTracker` folder
> is the reference "answer key" for the state after that lab (diff against it, or `cd` into it to
> catch up). (`c5`–`c10` are Day 2.)

For the full guided setup and code tour, see the
[Lab Workbook → C0: Set Up & Explore](../labs-instructions/00-c0-setup-and-explore.md); for a
narrative tour of the solution structure and stack, see [The BookTracker App](02-booktracker-app.md).

## You're ready when…

- [ ] `dotnet --version` and `git --version` both return versions
- [ ] `claude --version` shows the stable build, **2.1.332** on December 8 (newer? run `claude install stable`)
- [ ] `claude "What is today's date?"` returns a sensible answer (you're authenticated)
- [ ] BookTracker is cloned, you're in **`src/c0/BookTracker`** (the Day 1 starter checkpoint), and
      `dotnet build` succeeds

If every box is checked, you're set for Section 1. If you're stuck on one, ask me in the meeting chat as
soon as the session opens, rather than during the first lab.
