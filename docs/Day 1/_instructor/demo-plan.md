# Day 1 — Instructor Demo Plan

> **This folder is instructor-only.** The leading underscore (`_instructor`) tells Retype to
> ignore it at build time, so nothing here publishes to the site. To publish or gate it instead,
> rename the folder and set `visibility: protected` in the page frontmatter.

> **Summary — what this page covers**
> Every instructor-led Day 1 demo: purpose, exact prompts, setup, recovery, and teaching
> callouts. Paste the full demo scripts here. The revised Section 2 demos are the priority.

## Demo inventory (revised)

| # | Demo | Section | Scheduled | Duration | Risk | Internet |
|---|------|---------|-----------|----------|------|----------|
| 1 | Installation Walk-Through | 1 | 9:25 AM | 20 min | Medium | Install only |
| 2 | CLAUDE.md Creation | 1 | 9:45 AM | 10 min | Low | No |
| 3 | Live Codebase Exploration | 1 | 10:00 AM | 20 min | Low | No |
| D-STEER | The Steering Decision (table live) | 2 | 10:48 AM | 5 min | Low | No |
| D4 | Skill **Folder** + `/name` trigger | 2 | 11:05 AM | 8 min | Low | No |
| D4b | **Rules** — path-scoped in C# | 2 | 11:16 AM | 7 min | Low | No |
| D5 | Subagent (**markdown**) + Agent View | 2 | 11:38 AM | 12 min | Medium | No |
| D6 | Guardrail Hook (`PreToolUse` exit 2) | 2 | 12:00 PM | 8 min | Low | No |
| D6b | Package as Plugin | 2 | 12:08 PM | 4 min | Low | No |
| 8 | GitHub MCP Server | 3 | 2:30 PM | 20 min | **High** | **Yes** |
| 9 | Domain Modeling | 4 | 3:45 PM | 6 min | Low | No |
| 9b | **Debugging from a Stack Trace** | 4 | 3:51 PM | 6 min | Low | No |
| 10 | Full Feature from Spec | 4 | 4:05 PM | 17 min | Medium | No |

> Solution-specific names (the `add-api-endpoint` skill, `block-destructive.cs`, the
> `BookTracker.*` projects) follow the Lab pages. **The Section 2 scripts exist in the update
> package — drop the canonical versions in over these drafts.**
>
> **Working directory:** the app ships as checkpoint folders `src/c0/BookTracker` … `src/c10/BookTracker`.
> For a continuous live demo, start in **`src/c0/BookTracker`** (the Day 1 starter) and carry your work
> forward as you build toward `c4` across the day. The staged Section 2 `.claude/` artifacts match `c2`,
> the `.mcp.json` matches `c3`, and the `specs/` + Reading Progress match `c4` — pull from those
> checkpoint folders if you demo a section standalone.

### Demo 1 — Installation Walk-Through (Section 1, 9:25, ~20 min, Medium · install only)

- **Purpose:** get any stragglers to a working `claude` install live.
- **Teaches:** install paths (native installer: `curl | bash` on macOS/Linux, the `[scriptblock]` form in Windows PowerShell, both ending in `stable`), OAuth vs API key.
- **Setup:** a clean terminal (PowerShell on Windows).
- **Execution:** `curl -fsSL https://claude.ai/install.sh | bash -s stable` (Windows: `& ([scriptblock]::Create((irm https://claude.ai/install.ps1))) stable`) → `claude --version` → `claude` (browser
  OAuth) → smoke test `claude "What is today's date?"`.
- **Recovery:** if install fails, fall back to an attendee who's already set up; ask blocked attendees
  to post the error in the meeting chat and work through it during Lab 1. Most issues are a terminal opened before the install (open a new one) or `PATH`.
- **Callouts:** same agent, three surfaces; today we run in the terminal.

### Demo 2 — CLAUDE.md Creation (Section 1, 9:45, ~10 min, Low)

- **Purpose:** show CLAUDE.md is the project briefing, loaded at session start.
- **Teaches:** `/init` to scaffold, `#` to append, "facts not prohibitions."
- **Setup:** BookTracker cloned, `claude` running from `src/c0/BookTracker` (the Day 1 starter checkpoint).
- **Execution:** `/init` → trim the scaffold to a map (description, 4 commands, architecture) → add a
  fact mid-session with `#`.
- **Recovery:** if `/init` over-generates, edit live — that's the teaching point (it's a map, not a
  junk drawer).
- **Callouts:** keep it under ~200 lines; prohibitions become hooks in Section 2.

### Demo 3 — Live Codebase Exploration (Section 1, 10:00, ~20 min, Low)

- **Purpose:** preview Lab 1 — Claude reads before it answers.
- **Teaches:** grounding; verifying Claude's output.
- **Setup:** BookTracker open in `claude`.
- **Execution:** run the architecture-overview prompt; have Claude cite the files it read; then ask a
  gap-analysis question and **spot one inaccuracy live**.
- **Recovery:** none needed (offline). If Claude is too fast, slow down and read its file reads aloud.
- **Callouts:** "if Claude can't see it, it may invent it" — grounding beats recall.

### Demo D-STEER — The Steering Decision, table live (Section 2, 10:48, ~5 min, Low)

- **Purpose:** anchor the whole section on "where does an instruction belong?"
- **Teaches:** the seven-methods table by column; the three decisions.
- **Setup:** the Steering Reference Card on screen.
- **Execution:** walk the table columns (when it loads · compaction · cost · authority); land the
  three decisions (every-time→hook, never→not-CLAUDE.md, 30-line procedure→skill).
- **Recovery:** purely conceptual — no failure mode.
- **Callouts:** the more deterministic/always-needed, the lower it lives.

### Demo D4 — Skill Folder + `/name` trigger (Section 2, 11:05, ~8 min, Low) *(CORRECTION)*

- **Purpose:** show skills are **folders**, not single files.
- **Teaches:** `SKILL.md` + `references/` + `scripts/`; description = trigger; auto-match.
- **Setup:** the `add-api-endpoint` skill folder staged under `.claude/skills/`.
- **Execution:** show the folder layout; trigger by **auto-match** (don't name it) —
  *"Add a GET /books/{id}/reviews endpoint…"* — and watch Claude pick up the skill from its description.
- **Recovery:** if it doesn't auto-match, the description is too vague — show the fix live.
- **Callouts:** the **Gotchas** section is the high-value part; folders are the unit.

### Demo D4b — Rules, path-scoped in C# (Section 2, 11:16, ~7 min, Low) *(NEW)*

- **Purpose:** introduce the new Rules feature.
- **Teaches:** `.claude/rules/*.md` + `paths:` globs; unscoped vs path-scoped; `/memory`.
- **Setup:** `api-endpoints.md` + `data-access.md` rules staged.
- **Execution:** open a file under `BookTracker.Api/Endpoints/`, run `/memory`, show the
  `api-endpoints` rule loaded; open a file elsewhere, show it **not** loaded.
- **Recovery:** if a rule doesn't fire, check the glob and that it's project-level (user-level
  `paths:` is unreliable).
- **Callouts:** rules load on **read**, not create — make creation-time rules unscoped.

### Demo D5 — Subagent (markdown) + Agent View (Section 2, 11:38, ~12 min, Medium) *(CORRECTION)*

- **Purpose:** show subagents are **`.md`**, not `.yaml`; then show background sessions, Agent
  View, and `/goal`, which replace the old async-subagent demo. Demo only, not hands-on (quota).
- **Teaches:** `.claude/agents/<name>.md` (frontmatter + system prompt), isolated context, `model:`
  cost lever; `claude --bg` and `/bg` start background sessions, `claude agents` shows them all,
  `/goal <condition>` keeps one working until an evaluator agrees the condition holds.
- **Setup:** the `test-writer.md` subagent (Sonnet 5.5) staged; `claude agents` opens on the demo
  account; the permission mode indicator checked (Auto lets background sessions run unattended).
- **Execution:** show the subagent file, delegate once in the foreground, start one background
  session with `claude --bg`, send the current one there with `/bg`, open `claude agents`, attach,
  set a `/goal` with a stop clause.
- **Recovery (Medium):** if Agent View is off or a session is slow, use the screenshots; if a
  session stops for a permission prompt, make that the bridge to the permission ladder slide.
- **Callouts:** skill = in-thread/steerable; subagent = out-of-sight/summary; background session =
  a whole session you check on later. Not a steering method: it changes where work runs.

### Demo D6 — Guardrail Hook, `PreToolUse` exit 2 (Section 2, 12:00, ~8 min, Low)

- **Purpose:** the real guardrail — deterministic, not a CLAUDE.md line.
- **Teaches:** `PreToolUse` exit 2 **blocks**; registering hooks in `settings.json`.
- **Setup:** `block-destructive.cs` (warmed once with `dotnet run`) + the `settings.json` registration staged; **fresh
  session** so settings reload.
- **Execution:** ask Claude to run a destructive command (`rm -rf`); watch it get **blocked** with the
  stderr reason; then make a real edit and watch the `PostToolUse` build hook fire.
- **Recovery:** if the hook doesn't fire, you forgot the fresh session or launched from the wrong folder; fix live.
- **Callouts:** a CLAUDE.md "never" is a suggestion; an exit-2 hook is enforcement.

### Demo D6b — Package as Plugin (Section 2, 12:08, ~4 min, Low) *(lab lead-in)*

- **Purpose:** bundle the kit for the team.
- **Teaches:** `.claude-plugin/plugin.json` makes `.claude/` a plugin (skill + subagent found by convention); commit `.claude/`; the .NET kit as the one-command install.
- **Setup:** `.claude/.claude-plugin/plugin.json` staged; `claude plugin validate .claude` passes.
- **Execution:** show the manifest; run `claude plugin validate .claude` to show the skill and subagent found by convention; `git add .claude`; end on `claude plugin install dotnet-kit --marketplace cwoodruff/dotnet-claude-code-kit` (on screen; running it is optional and needs GitHub).
- **Recovery:** if validate says "No manifest found", the manifest isn't at `.claude/.claude-plugin/plugin.json`; if GitHub is unreachable, show the install command without running it.
- **Callouts:** check `.claude/` into the repo or publish to a marketplace.

### Demo 8 — GitHub MCP Server (Section 3, 2:30, ~20 min, **High** · internet)

- **Purpose:** drive a real MCP server; ends by creating an issue.
- **Teaches:** host/client/server; `claude mcp add` (remote HTTP, PAT); `claude mcp list`.
- **Setup:** PAT created (slow step — do before); GitHub MCP registered.
- **Execution:** list open issues → propose a fix for one → **create the "Add Reading Progress
  tracking" issue** (watch the permission prompt fire on the outward action).
- **Recovery (High — have a recorded backup):** if network/GitHub is down, use the offline fallback
  (git log + write the issue to `proposed-issues/reading-progress.md`); play the recorded demo.
- **Callouts:** today you *use* a server; Day 2 you *build* one in C#. The issue you just filed is
  the **Lab 4** feature — file it now, build it after lunch.

### Demo 9 — Domain Modeling (Section 4, 3:45, ~6 min, Low)

- **Purpose:** architecture under real constraints.
- **Teaches:** trade-off analysis; three options + a recommendation.
- **Setup:** BookTracker open; a constraint stated (e.g. 10k concurrent readers on one VM).
- **Execution:** ask for three options with effort estimates and a recommendation; capture as a MADR ADR.
- **Recovery:** none (offline).
- **Callouts:** analyze under constraints, not in the abstract; commit the ADR.

### Demo 9b — Debugging from a Stack Trace (Section 4, 3:51, ~6 min, Low) *(new)*

- **Purpose:** the debugging loop — root cause, not symptom.
- **Teaches:** paste failing output → read source/tests first → root cause → reproduce → fix → verify.
- **Setup:** a deliberately introduced bug (off-by-one in page validation, or `completed → reading`).
- **Execution:** paste the failing output; have Claude read first, find the **root cause**, write a
  failing test that reproduces it, then fix the **source** and watch the test pass.
- **Recovery:** none (offline). If the fix is too quick, surface the reproduce-before-fixing step.
- **Callouts:** fix the source, not the test; the PostToolUse hook surfaces failures automatically.

### Demo 10 — Full Feature from Spec (Section 4, 4:05, ~17 min, Medium)

- **Purpose:** the full acceleration loop, live.
- **Teaches:** spec → review → implement against spec + rules → build after each change.
- **Setup:** the Reading Progress spec ready; `.claude/` config loaded.
- **Execution:** write/skim the spec, have Claude review it for gaps **before** implementing, then
  implement scope, pausing before >4 file changes; narrate reviewing each diff and pushing back once.
- **Recovery (Medium):** if implementation drifts, point at the spec/rule it violated and have Claude
  correct it — that *is* the lesson.
- **Callouts:** review the spec (cheap) before the code (expensive); stay in the loop.

## Pre-workshop checklist (night before)

- [ ] **`claude` installs and authenticates** on the demo machine; smoke test returns a date.
- [ ] **BookTracker cloned**; `dotnet build` succeeds from `src/c0/BookTracker/` (the Day 1 starter checkpoint).
- [ ] **Stage the `.claude/` artifacts** for Section 2: the `add-api-endpoint` **skill folder**, the
      `test-writer.md` subagent, the `api-endpoints`/`data-access` **rules**, `settings.json`, the
      `block-destructive.cs` hook (warmed once with `dotnet run`), and `.claude/.claude-plugin/plugin.json`.
- [ ] **Remove stale artifacts:** any **single-file skills** and any **`.claude/agents/*.yaml`** —
      skills are folders, subagents are `.md`.
- [ ] **Verify the guardrail hook blocks** (`PreToolUse` exit 2) from a **fresh** session.
- [ ] **`claude plugin validate .claude`** passes in `src/c1/BookTracker/`, and `claude agents` opens on the demo account.
- [ ] **The .NET kit is installed** (`claude plugin install dotnet-kit --marketplace cwoodruff/dotnet-claude-code-kit`) for the Section 4 `/dotnet-review` vs `/code-review` beat.
- [ ] **GitHub PAT** created for Demo 8; GitHub MCP registered; **recorded backup** ready (High risk).
- [ ] **A deliberate bug** staged for Demo 9b; the Reading Progress **spec** ready for Demo 10.
