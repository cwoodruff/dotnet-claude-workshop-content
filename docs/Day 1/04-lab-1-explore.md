---
label: "Lab 1 · Explore"
icon: beaker
order: 1720
tags: [day-1, lab]
---

# Lab 1 — Install, Configure & Explore BookTracker

> **Summary — what this page covers**
> The first hands-on lab. By the end, every attendee has a working Claude Code session against
> BookTracker and a committed CLAUDE.md. Three parts: install/authenticate, author CLAUDE.md,
> run five exploration prompts. Keep instructions copy-paste exact.

**Duration: 50 min · Deliverable: functioning Claude Code session + committed CLAUDE.md**

> 🏁 **Starting point:** this lab works from the **`src/c0/BookTracker`** checkpoint — the
> deliberately imperfect Day 1 starter you set up in
> [Before You Begin](01-before-you-begin.md#clone-booktracker). Haven't cloned it yet? The
> **[Lab Workbook → C0: Set Up & Explore](../labs-instructions/00-c0-setup-and-explore.md)** walks
> through the clone, build, and code tour. Your Lab 1 deliverable (a committed `CLAUDE.md`) matches
> the `src/c1/BookTracker` reference snapshot.

> 📓 **Step-by-step build instructions:** follow the **[Lab Workbook → C1: Write CLAUDE.md](../labs-instructions/01-c1-claude-md.md)** for the exact commands, file targets, and the checkpoint to reach.

## Part A — Install & authenticate (15 min)

From the `src/c0/BookTracker` folder (the Day 1 starter checkpoint), confirm Claude Code runs and is
authenticated:

```bash
claude --version
claude "Hello — what is today's date?"
```

**Per-OS notes:**

- **macOS / Linux** — run these in your normal terminal.
- **Windows** — run them in PowerShell or Windows Terminal.
- If `claude --version` isn't found, open a new terminal (the installer updates `PATH`), then
  reinstall if needed: `curl -fsSL https://claude.ai/install.sh | bash -s stable` (macOS/Linux) or
  `& ([scriptblock]::Create((irm https://claude.ai/install.ps1))) stable` (Windows PowerShell).
- `claude --version` should report the stable build, **2.1.332** on December 8. If it shows a newer build, run `claude install stable`.
- The first time you run `claude`, it prompts you to **authenticate** — sign in with your
  Claude.ai subscription (browser) or use an API key. See
  [Before You Begin](01-before-you-begin.md#install--authenticate-claude-code).

> Stuck on install? Ask me in the meeting chat early rather than burning lab time.

## Part B — Author your CLAUDE.md (15 min)

Create your project `CLAUDE.md` in the solution folder (`src/c0/BookTracker/`, next to
`BookTracker.sln`) — the starter ships without one. Write a complete one that must include:

- **Project description** — purpose, stack, .NET version
- **The four essential commands** — build, test, run, migrations
- **At least five project-specific conventions** — the ones from
  [The BookTracker App](02-booktracker-app.md#conventions-youll-formalize-today)
- **Architecture notes** — the project dependency structure you confirmed in Part C / Section 1

> **Tip:** run `/init` to scaffold a starting CLAUDE.md from the codebase, then **edit it** — don't
> ship the raw scaffold. Make sure all four pieces above are present and *accurate*.

> **Teaching note (carry into Section 2):** keep CLAUDE.md for **facts and soft conventions** —
> "the API uses Minimal APIs," "prefer DTOs over entities." A hard **"never do X"** prohibition
> (never run `rm -rf`, never commit secrets) does **not** reliably bind the model from a CLAUDE.md
> line — it's guidance, not a guardrail. Real guardrails are deterministic **hooks and permissions**,
> which you'll build in [Section 2](05-section-2-steering.md). So don't lean on CLAUDE.md to *stop*
> Claude from doing something; lean on it to *inform* Claude.

Commit it:

```bash
git add CLAUDE.md
git commit -m "feat: configure CLAUDE.md for workshop"
```

## Part C — Codebase exploration (20 min)

Run these in order in the REPL. **Spend ~60s checking each answer against the real code** — the
skill you're practicing is *verifying* Claude, not trusting it. (Per Section 1: grounded answers
beat recall, so notice when Claude reads files before answering.)

**1. Architecture overview**

```text
Read the BookTracker solution. Give me an architecture overview: the projects, each one's
responsibility, and the dependency direction between them. Cite the files you used.
```
*Check:* does the dependency direction match — Core depends on nothing, Data → Core, Api → Core + Data?

**2. Quality assessment**

```text
Assess the code quality of this solution. Call out concrete strengths and weaknesses —
naming, structure, error handling, consistency — and point to specific files and lines.
```
*Check:* are the cited files/lines real, or did it generalize? Open one and confirm.

**3. Gap analysis**

```text
What's missing for production readiness? Check specifically for authentication, logging,
health checks, caching, and observability. For each, tell me whether it exists, where, and
what's absent.
```
*Check:* pick one "missing" item and verify it's actually absent (not just unread).

**4. EF Core exploration**

```text
Explain the data layer. Read BookTracker.Data: describe the DbContext, the entities and their
relationships, and the existing migrations. Then show me how I'd add a new migration.
```
*Check:* do the entities and relationships match what's in the code?

**5. Test coverage**

```text
Read BookTracker.Tests. What is currently tested, and what are the most important untested
code paths? List the top three tests you'd write first and why.
```
*Check:* are the "untested paths" genuinely untested? This previews Section 4's testing work.

## Checkpoint

- [ ] `claude --version` returns a version
- [ ] Claude read your CLAUDE.md on startup
- [ ] Architecture overview matched the code
- [ ] You spotted at least one inaccuracy in Claude's analysis
- [ ] CLAUDE.md committed to your fork

## Bonus — The Legacy Audit

No time pressure — do this over lunch or after the day. Point Claude at the messier
**`BookTracker-Legacy`** variant and have it produce three artifacts:

1. A **full audit report** — code smells, security issues, performance risks, and outdated patterns,
   each tied to specific files.
2. A **phased migration plan** — concrete steps to bring it up to the modern BookTracker's standards,
   sequenced so each phase ships safely.
3. A **one-page executive summary** — the risks and the plan, written for a non-technical stakeholder.

This is a preview of the architecture and refactoring work in [Section 4](09-section-4-sdlc.md).
