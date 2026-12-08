---
label: "Lab 2 · Steer"
icon: beaker
order: 1580
tags: [day-1, lab]
---

# Lab 2 — Steer Your Workflow

> **Summary — what this page covers**
> The revised hands-on lab for Section 2. Attendees split their CLAUDE.md into path-scoped
> rules, build a real **skill folder**, add a **guardrail hook** that blocks destructive
> commands, and wrap it all into a minimal **plugin** — all committed under `.claude/`. This
> replaces the old "slash commands + single-file skill + hook" lab.

**Duration: 55 min · Deliverable: a `.claude/` directory (rules + skill folder + guardrail hook + plugin manifest), committed**

> 🏁 **Starting point:** work from the **`src/c1/BookTracker`** checkpoint (the state after the previous lab). Your deliverable matches the **`src/c2/BookTracker`** reference snapshot; `cd` into `src/c1/BookTracker` to pick up here if you fell behind.

> 📓 **Step-by-step build instructions:** follow the **[Lab Workbook → C2: Steering Kit](../labs-instructions/02-c2-steering-kit.md)** for the exact commands, file targets, and the checkpoint to reach.

> Keep the [Steering Reference Card](11-steering-reference-card.md) open — it has the decision
> table and copy-paste starters for everything below. If you get stuck, working versions of every
> file ship in the repo under `.claude/`.

## Part A — Split CLAUDE.md into Rules (12 min)

**Goal:** move the *conventions* you put in your Lab 1 CLAUDE.md into focused, **path-scoped rules**,
and trim the root CLAUDE.md back to a map (facts, commands, architecture).

```bash
mkdir -p .claude/rules
```

Create two path-scoped rules. A rule is Markdown with a `paths:` glob in its frontmatter:

```markdown
---
paths:
  - "BookTracker.Api/Endpoints/**/*.cs"
---
# API endpoint conventions
- Keep endpoints thin — business logic lives in Core services.
- Accept and return DTOs, never EF entities.
- Async all the way; thread the CancellationToken through.
```

1. `.claude/rules/api-endpoints.md` — `paths:` `BookTracker.Api/Endpoints/**/*.cs`
2. `.claude/rules/data-access.md` — `paths:` `BookTracker.Data/**/*.cs` (parameterized queries only,
   async EF methods, migrations live in `BookTracker.Data`)

Now **delete those same conventions from CLAUDE.md** so they live in exactly one place.

**Verify:** run `/memory` to see what's loaded. Open a file under `BookTracker.Api/Endpoints/` and
confirm the `api-endpoints` rule loads; note that it does **not** load when you're working
elsewhere. (Recall the Section 2 gotcha: path-scoped rules load on **read**, not create.)

## Part B — Build a skill *folder* (18 min)

**Goal:** a reusable *procedure* for adding an endpoint — the kind of multi-step task that belongs
in a skill, not CLAUDE.md.

```bash
mkdir -p .claude/skills/add-api-endpoint/references
```

Write `SKILL.md`. The **description is the trigger, written for the model** — phrase it the way a
user would ask, so Claude auto-matches it:

```markdown
---
name: add-api-endpoint
description: Use when adding a new HTTP endpoint to BookTracker.Api — creating the route,
  handler, request/response DTOs, and wiring it into the Minimal API. Triggers on requests like
  "add an endpoint", "expose a new route", "create a GET/POST for ...".
---
# Add an API endpoint

## Procedure
1. Read `references/endpoint-pattern.md` and an existing endpoint to match the house style.
2. Define request/response DTOs in `BookTracker.Core/Dtos`.
3. Add the handler and map the route in `BookTracker.Api`.
4. Build, then add a test mirroring `BookTracker.Tests`.

## Gotchas
- Never return an EF entity — map to a DTO.
- Validate inputs before touching the data layer.
- (Add the non-obvious traps you hit — this section is the high-value part.)
```

- Add a short `references/endpoint-pattern.md` showing the canonical endpoint shape to mirror.
- **Test by auto-match** — *don't* name the skill, just describe the work:
  `Add a GET /books/{id}/reviews endpoint returning reviews sorted by date.`
  Watch Claude pick up the skill from its description.

## Part C — A guardrail hook (15 min)

**Goal:** a *deterministic* block on destructive commands — the thing a CLAUDE.md "never do X" line
**cannot** reliably enforce.

Create `.claude/hooks/block-destructive.cs`. It's a .NET 10 file-based app: one C# file, no project,
run with `dotnet run`, so the same hook works on macOS, Linux and Windows. A `PreToolUse` hook
receives the tool call as JSON on stdin; **exit `2` to block** and write the reason to stderr so
Claude sees it:

```csharp
// PreToolUse guardrail for the Bash and PowerShell tools: refuse destructive commands.
// One C# file, same on macOS, Linux and Windows. Registered in settings.json as:
//   dotnet run .claude/hooks/block-destructive.cs
// Claude Code sends the tool call as JSON on stdin. Exit 2 blocks the call and the
// stderr message goes back to Claude as the reason. Exit 0 lets it run.
using System.Text.Json;
using System.Text.RegularExpressions;

(string Pattern, string Reason)[] rules =
[
    (@"\brm\b(?=.*\s-(-recursive\b|[a-z]*r))(?=.*\s-(-force\b|[a-z]*f))", "recursive force delete ('rm -rf')"),
    (@"\bRemove-Item\b(?=.*\s-Recurse\b)(?=.*\s-Force\b)", "recursive force delete ('Remove-Item -Recurse -Force')"),
    (@"\b(del|erase|rd|rmdir)\b.*\s/s\b", "recursive delete ('del /s', 'rd /s')"),
    (@"\bgit\s+reset\s+--hard\b", "discarding commits and changes ('git reset --hard')"),
    (@"\bgit\s+push\b.*(--force|\s-f\b)", "force push ('git push --force')"),
    (@"\bgit\s+clean\b(?=.*\s-([a-z]*f|-force\b))", "deleting untracked files ('git clean -f')"),
    (@"\bdrop\s+(table|database)\b", "dropping a table or database"),
];
var timeout = TimeSpan.FromSeconds(1);

try
{
    using var doc = JsonDocument.Parse(await Console.In.ReadToEndAsync());
    var root = doc.RootElement;
    var command = "";
    if (root.ValueKind == JsonValueKind.Object &&
        root.TryGetProperty("tool_input", out var toolInput) &&
        toolInput.ValueKind == JsonValueKind.Object &&
        toolInput.TryGetProperty("command", out var value) &&
        value.ValueKind == JsonValueKind.String)
    {
        command = value.GetString() ?? "";
    }

    // Join continued lines (PowerShell backtick, bash backslash) so a command split
    // across lines is checked as one line.
    command = Regex.Replace(command, @"[`\\][ \t]*\r?\n", " ", RegexOptions.None, timeout);

    foreach (var (pattern, reason) in rules)
    {
        if (Regex.IsMatch(command, pattern, RegexOptions.IgnoreCase, timeout))
        {
            await Console.Error.WriteLineAsync($"Blocked by guardrail: {reason} is not allowed. " +
                "Use a safer alternative (for example dotnet clean, or delete specific files).");
            return 2;
        }
    }

    return 0;
}
catch (Exception ex)
{
    // Fail closed: if the guardrail can't check the command, it doesn't let it through.
    await Console.Error.WriteLineAsync($"Blocked by guardrail: could not check the command ({ex.GetType().Name}).");
    return 2;
}
```

Warm it up once by hand. The first `dotnet run` compiles the file and takes a few seconds; after
that it runs from the build cache, so Claude's first real tool call isn't the slow one. This works
the same in bash, zsh and PowerShell:

```bash
echo '{"tool_input":{"command":"rm -rf bin"}}' | dotnet run .claude/hooks/block-destructive.cs
```

It prints the "Blocked by guardrail" line and exits with code 2. Keep the file in `.claude/hooks/`
at the solution root: a loose `.cs` file inside a project folder would get compiled into that
project.

Register the guardrail (`PreToolUse` on Bash and PowerShell; on Windows Claude Code runs commands
through its PowerShell tool) **and** a build hook (`PostToolUse` on edits) in
`.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      { "matcher": "Bash|PowerShell", "hooks": [
        { "type": "command", "command": "dotnet run .claude/hooks/block-destructive.cs" }
      ]}
    ],
    "PostToolUse": [
      { "matcher": "Edit|Write", "hooks": [
        { "type": "command", "command": "dotnet build" }
      ]}
    ]
  }
}
```

**Test it:** start a **fresh session** (so settings reload), ask Claude to run a destructive command,
and watch it get **blocked** with the reason. Then make a real edit and watch the **build hook fire**
— if the build breaks, Claude sees the failure and self-corrects.

## Part D — Package as a plugin (10 min)

**Goal:** bundle the skill and subagent so a teammate gets them in one install.

Make `.claude/` itself the plugin: add `.claude/.claude-plugin/plugin.json` with the metadata. The
skill folder and the subagent are discovered by convention from the folders around it, so the
manifest doesn't list them:

```json
{
  "name": "booktracker-kit",
  "version": "0.1.0",
  "description": "BookTracker steering kit: API/data rules, the add-api-endpoint skill, and a destructive-command guardrail."
}
```

Check it the way Claude Code will read it:

```bash
claude plugin validate .claude
```

You should see `booktracker-kit:add-api-endpoint` and `booktracker-kit:test-writer` listed and
**Validation passed**. (Warnings about a missing README, license, or icon only matter if you submit
it to a public plugin directory.) Rules and the `settings.json` hooks aren't plugin components, so
they ride along in the repo, not in the plugin.

Commit everything:

```bash
git add .claude
git commit -m "feat: steer Claude Code — rules, skill, guardrail hook, plugin"
```

## Checkpoint

- [ ] `/memory` shows the path-scoped rule loading only on a matching file
- [ ] `add-api-endpoint` is a **folder** with a `SKILL.md`, and it auto-applied
- [ ] The `PreToolUse` hook **blocked** a destructive command (exit 2) and Claude saw why
- [ ] The build hook fired on write and Claude self-corrected a failure
- [ ] `claude plugin validate .claude` passes
- [ ] Everything under `.claude/` committed, including the plugin manifest

> **Starter artifacts:** working versions of every file above ship in the repo under
> `.claude/` (skill folder, subagent, rules, `settings.json`, hook script, plugin manifest).
> Attendees can reference them if they get stuck.

## Bonus — Install the team kit, then extend it

No time pressure. This is what `booktracker-kit` looks like when a team finishes it: the .NET kit,
published as a plugin from its own marketplace repo. Install it in one command:

```bash
claude plugin install dotnet-kit --marketplace cwoodruff/dotnet-claude-code-kit
```

Start a fresh session in `BookTracker/` and look around:

- `claude plugin details dotnet-kit@dotnet-claude-code-kit` lists 17 skills and commands, 6
  subagents, and 3 hooks, with the token cost each one adds.
- `/dotnet-kit:dotnet-review` runs the six .NET failure-mode checks you'll meet in Section 4.
- The hooks are C# file-based apps, like your guardrail. Open one from the kit repo and compare.
- Rules can't ship in a plugin, so the kit has a `/dotnet-kit:setup-project` skill that copies its
  rules and CLAUDE.md template into a solution. Skip it here: BookTracker already has the rules
  you just wrote.

Then extend it. Fork the kit repo, add one skill folder of your own (e.g. a BookTracker-specific
review step), and install your fork with
`claude plugin install dotnet-kit --marketplace <you>/dotnet-claude-code-kit`.
