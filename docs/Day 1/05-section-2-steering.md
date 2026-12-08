---
label: "Section 2 · Steering"
icon: gear
order: 1650
tags: [day-1]
---

# Section 2 — Steering Claude Code

> **Summary — what this page covers**
> The heart of Day 1, and the section that received the big update. It reframes the advanced
> features around a single decision — **where does an instruction belong?** — judged by *when
> it loads, how it survives compaction, what it costs in context, and how much authority it
> carries.* Then it teaches CLAUDE.md done right, the **new Rules** feature, **skills as
> folders** (corrected), **subagents as markdown** (corrected), **hooks** as the real guardrail,
> and packaging everything as a **plugin**. Pair with **Lab 2** and the **Steering Reference Card**.

**10:45 AM – 12:30 PM · 105 min** — 50 min lecture/demo + 55 min lab

## Learning objectives

- Choose the right home for an instruction using four properties: when it loads, compaction
  behavior, context cost, authority
- Split an overgrown CLAUDE.md into focused, path-scoped **rules**
- Build a **skill as a folder** (`SKILL.md` + references/scripts); trigger by `/name` or auto-match
- Configure a **subagent** (markdown + YAML frontmatter); run one async
- Write **hooks** for deterministic automation — and know why a hook, not a CLAUDE.md line, is a guardrail
- Package a team setup as a **plugin**

## The steering model (lead with this)

Everything in this section answers one question: **where does an instruction belong?** You have
many places to put guidance for Claude, and they differ on four properties — **when it loads, how
it survives compaction, what it costs in context, and how much authority it carries.** Pick the home
that matches the job.

| Method | When it loads | Survives compaction | Context cost | Use it for |
|---|---|---|---|---|
| **CLAUDE.md (root)** | Session start; re-read after compaction | Yes (memoized) | Always in context — keep < 200 lines | Facts & soft conventions Claude needs all the time |
| **CLAUDE.md (subdir)** | On-demand, when working in that folder | Partial (reloads when relevant) | Low — only when you're in that area | Folder-specific facts |
| **Rules** | Always (unscoped) or on file-match (path-scoped) | Yes | Low–medium | Path-scoped coding conventions |
| **Skills** | On `/name`, or auto-match by description | n/a (invoked on demand) | Low until triggered (only the description sits in context) | A multi-step procedure (~30+ lines) |
| **Subagents** | When spawned | Isolated context; only the summary returns | Cheap to the parent — runs in its own window | Out-of-sight heavy work; a cost lever via `model:` |
| **Hooks** | On events (deterministic) | n/a (runs as code) | None — executes outside the model | "Every time X, do Y"; real guardrails (`PreToolUse` exit 2 blocks) |
| **Output styles** | Session config | n/a | Minimal | Changing how Claude formats responses |
| **Append-system-prompt** | Session start (flag) | Yes | Adds to every turn | One-off system-prompt additions |

**The three decisions you'll actually use:**

1. **"Every time X, always do Y" → hook** (the model *choosing* to run a formatter ≠ it running).
2. **"Never do X" → not a CLAUDE.md line.** Real guardrails are deterministic: hooks
   (`PreToolUse` exit 2 blocks), permissions, and **managed settings** (org-wide, non-overridable).
3. **A 30-line procedure → skill.** CLAUDE.md is for facts Claude needs all the time.

## Content

### Block 2A — Steering + CLAUDE.md done right (≈18 min)

**Steering (Topic 8).** Walk the table above column by column, then land the three decisions. The
mental shortcut: the more **deterministic** and **always-needed** a piece of guidance is, the
"lower" it should live (hook → rule → CLAUDE.md); the more **procedural** or **occasional**, the
more it belongs in a skill or subagent. *Demo: `D-STEER`.*

**CLAUDE.md as a map, not a junk drawer (Topic 9).** A root `CLAUDE.md` is loaded at session start,
**memoized**, and **re-read after compaction** — so it's in context on every turn. That power is
also its cost: every line you add is paid for on every request. Treat it as a **map** that points
Claude to where things are, not a junk drawer of everything you might ever want.

- **Root vs. subdirectory.** Root = always-loaded project briefing. A `CLAUDE.md` in a subfolder
  loads **on-demand** when Claude works in that area — use it for folder-specific facts so the root
  stays lean.
- **Keep it under ~200 lines.** If it's growing past that, the overflow usually wants to be a
  **rule** (a convention) or a **skill** (a procedure), not another CLAUDE.md paragraph.
- **Bootstrap and append.** `/init` scaffolds one from your codebase; start a line with `#`
  mid-session to append a fact.
- **Don't put** secrets or hard "never do X" prohibitions here — the first is a leak, the second
  isn't enforceable (see Block 2C).

### Block 2B — Rules + Skills (≈24 min)

**Custom commands — the light case (Topic 10).** A command is just a saved prompt: drop a Markdown
file in `.claude/commands/`, invoke it with `/name`, and pass input via the `$ARGUMENTS`
placeholder. Great for a one-shot reusable prompt. The rule of thumb: **when it needs *steps* or
judgment, it's not a command — it's a skill.**

**Skills are folders *(CORRECTION)* (Topic 11).** A skill is a **folder**, not a single file:

```text
.claude/skills/<name>/
  SKILL.md          # the procedure + metadata
  references/       # supporting docs the skill can point Claude to
  scripts/          # helper scripts the skill can run
```

- The skill's **description is its trigger, written for the model** — it's what lets Claude
  *auto-match* the skill to a request, so phrase it the way a user would ask. A vague description
  means the skill never fires.
- The **highest-value part is the `Gotchas` section** — the non-obvious traps. Don't waste lines
  stating the obvious; spend them on what Claude would otherwise get wrong.
- Skills are **lazy**: only the short description sits in context until the skill is triggered, so
  you can have many without bloating every turn. (There are nine skill categories; six matter for
  .NET work.) *Demo: `D4`.*

**Rules — new this version *(NEW)* (Topic 12).** Rules live in `.claude/rules/*.md` and carry an
optional `paths:` glob in their frontmatter:

- **Unscoped** (no `paths:`) = always loaded, like a focused slice of CLAUDE.md.
- **Path-scoped** = loaded only when Claude reads a file matching the glob (e.g. a C# data-access
  rule that fires under `BookTracker.Data/**/*.cs`).

In Lab 2 you'll **migrate the conventions from your Lab 1 CLAUDE.md into rules**, trimming the
root file back to a map. Two honest gotchas:

- **Rules load on *read*, not *create*.** A path-scoped rule fires when an existing matching file is
  read — so a rule meant to guide *creating* new files may not trigger. Make creation-time rules
  **unscoped**.
- **User-level `~/.claude/rules/` `paths:` is currently unreliable** — keep path-scoped rules at the
  **project level**. *Demo: `D4b`.*

### Block 2C — Subagents + Hooks (≈50 min)

**Subagents are markdown *(CORRECTION)* (Topic 13).** A subagent is a `.claude/agents/<name>.md`
file — **Markdown with YAML frontmatter** (`name`, `description`, optional `model`/`tools`); the
body is its **system prompt**. Key behaviors:

- It runs in **isolated context** — its own window — and only the **final summary returns** to your
  main thread. That keeps heavy, noisy work (large reads, exploratory analysis) from flooding your
  context.
- `model: claude-sonnet-5-5` is a **cost lever**: send mechanical work to a cheaper model while your
  main session stays on Opus 5.5.
- **Skill vs. subagent:** a skill runs **in-thread and stays steerable** as it goes; a subagent runs
  **out-of-sight and hands back a summary**. Reach for a subagent when you *don't* want the details
  in your main context. (Agent *teams* — several coordinated subagents — exist too; mentioned here in
  passing.)

**Agent View, background sessions, and `/goal` (Topic 14).** These replace "async subagents".
Instead of a subagent you wait on, a **whole session runs in the background**:

- `claude --bg "<prompt>"` starts one from the terminal and prints its id; `/bg` sends the session
  you're in to the background and frees the terminal.
- `claude agents` opens **Agent View**: every running session on one screen, including any that
  are waiting on you. `claude attach <id>` opens one; `claude stop <id>` stops it.
- `/goal <condition>` keeps a session working until the condition is met. An **evaluator model**
  checks it each time Claude would stop, and it reads only the conversation, not your files, so
  name visible evidence ("the `dotnet test` output shows 0 failed") and add a stop clause ("or
  three runs in a row have failed").
- A background session in **manual** mode stops at every permission prompt. **Auto** mode is what
  lets it run unattended, which is exactly why the next topic matters.

This isn't a row in the steering table: it changes *where work runs*, not where an instruction
lives. It's a demo, not a lab step, because several sessions at once spend quota quickly.
*Demo: `D5`.*

**The permission ladder.** Every session runs in one permission mode, shown in the prompt box.
From least to most autonomous:

| Mode | What runs without asking | Start with |
|---|---|---|
| Plan | Nothing changes; Claude reads and proposes | `--permission-mode plan` |
| Manual | Reads; asks before each edit or command | `--permission-mode manual` |
| Accept edits | File edits and common file commands | `--permission-mode acceptEdits` |
| Auto | Routine actions; a reviewer model screens the rest | `--permission-mode auto` |
| Bypass | Everything (sandboxes with no internet only) | `--dangerously-skip-permissions` |

`Shift+Tab` cycles manual → accept edits → plan → auto (when your account has it) → manual. A fresh
interactive session starts in **auto** if your account has it and **manual** otherwise; `claude -p`
runs start in manual. A repo can't move you up the ladder on its own: a `defaultMode` of `auto` or
`bypassPermissions` in a project's `.claude/settings.json` is ignored with a warning. Only your
user settings, managed settings, or a launch flag can grant those.

**Auto mode is not a guardrail. Hooks are.** Auto mode is a *model* judging each action, so it's
usually right. A hook is *code*, so it does the same thing every time it runs.

**Hooks — the real guardrail (Topic 15).** Hooks are deterministic automation that runs **as code**,
on events, outside the model's choice:

- **Events:** `SessionStart`, `PreToolUse`, `PostToolUse`, `Stop`, `PreCompact`.
- **Five types:** command, HTTP, mcp_tool, prompt, agent.
- **Register** them in `settings.json`, in **managed settings** (org-wide), or in a **skill's
  frontmatter**.
- A **`PreToolUse` hook that exits with code 2 blocks the action.** *This* is why "never do X" is a
  hook, not a CLAUDE.md line: a CLAUDE.md prohibition is a suggestion the model may follow; a
  `PreToolUse` exit-2 hook is enforcement that *cannot* be skipped. *Demo: `D6` — the guardrail.*
- **Write the hook in C#.** A command hook is any program that reads JSON on stdin and sets an exit
  code. The workshop's guardrail is a .NET 10 file-based app (`dotnet run
  .claude/hooks/block-destructive.cs`) with matcher `Bash|PowerShell`, so it runs the same on macOS,
  Linux and Windows with nothing but the .NET SDK.

**Plugins (Topic 16).** A plugin **bundles** skills + subagents + commands + hooks + output styles
into one installable unit. The manifest lives at `.claude-plugin/plugin.json` and everything else
is found by convention. **Check `.claude/` into the repo** so the whole team inherits the same
setup, or **publish to a marketplace** so anyone installs it in one command. The .NET kit is the
finished example: `claude plugin install dotnet-kit --marketplace cwoodruff/dotnet-claude-code-kit`.
Rules aren't a plugin component, so they still live in the repo. *Demo: `D6b` (the lab lead-in).*

> **What changed from the previous version of this section** (call out for returning attendees):
> skills are **folders** (not single files), subagents are **`.md`** (not `.yaml`), **Rules** is
> new, and hard prohibitions belong in **hooks/permissions**, not CLAUDE.md.

## Demos referenced here

`D-STEER` · `D4` (skill folder) · `D4b` (rules) · `D5` (subagent + Agent View) · `D6` (guardrail hook)
· `D6b` (plugin). [Scripts in `_instructor/demo-plan.md`.]

→ Continue to [**Lab 2**](06-lab-2-steer.md) · keep the [**Steering Reference Card**](11-steering-reference-card.md) open.
