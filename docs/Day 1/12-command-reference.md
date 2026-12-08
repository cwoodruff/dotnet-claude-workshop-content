---
label: Command Reference
icon: list-unordered
order: 1160
tags: [day-1]
---

# Claude Code — Command Reference

> **Summary — what this page covers**
> A quick-reference of how to install and operate Claude Code across all three surfaces (terminal,
> VS Code, JetBrains) plus the CLI and in-session slash commands used across Day 1. Keep it
> scannable — attendees will pin this. Fill in one-line descriptions and group as below.

## Install & operate across surfaces

| Surface | Install | Operate |
|---|---|---|
| **Terminal** | `curl -fsSL https://claude.ai/install.sh \| bash -s stable` (Windows PowerShell: `& ([scriptblock]::Create((irm https://claude.ai/install.ps1))) stable`); `claude install stable` moves an existing install to the stable build (2.1.332 on December 8) | `claude` (REPL) · `claude "prompt"` (one-shot) |
| **VS Code** | `code --install-extension anthropic.claude-code` | Inline diff review · "Add to Claude Code context" · clickable permission UI |
| **JetBrains (Rider/IntelliJ)** | Marketplace → "Claude Code" → install → restart | Uses the JetBrains merge tool for diff review |

> Same agent, same `.claude/` config (CLAUDE.md, rules, skills, hooks) on every surface — only the
> diff/permission UI differs. Authenticate once: `claude` (OAuth) or `ANTHROPIC_API_KEY`.

## Starting & running

| Command | Does |
|---|---|
| `claude` | Start the interactive REPL |
| `claude "prompt"` | One-shot mode |
| `claude --help` | Full command reference |
| `claude --continue` | Resume the previous session |
| `claude --resume <id>` | Resume a specific session |
| `claude --permission-mode plan` | Start in plan mode (read and propose, no edits) |
| `claude --permission-mode manual` | Ask before every edit or command (older name: `default`) |
| `claude --permission-mode acceptEdits` | File edits and common file commands run without asking |
| `claude --permission-mode auto` | Routine actions run; a reviewer model screens the rest (only if your account has auto mode) |
| `claude --permission-mode dontAsk` | Anything that would prompt is denied instead (scripted runs) |
| `claude --permission-mode bypassPermissions` | Nothing asks (same as `--dangerously-skip-permissions`; sandboxes only) |
| `claude --bg "prompt"` | Start a background session; prints its id |
| `claude agents` | Agent View: every running session in one screen |
| `claude attach <id>` / `claude logs <id>` / `claude stop <id>` | Open, read, or stop a background session |
| `claude plugin install dotnet-kit --marketplace cwoodruff/dotnet-claude-code-kit` | Install the .NET kit plugin |
| `claude plugin validate <dir>` | Check a plugin manifest and list what it provides |

## In-session (slash commands)

| Command | Does |
|---|---|
| `/help` | In-session help |
| `/init` | Generate a starter CLAUDE.md from the project |
| `/memory` | Show which CLAUDE.md / rules are currently loaded |
| `/context` | Visualize what's using the context window right now |
| `/compact` | Summarize the conversation and continue |
| `/clear` | Clear context between tasks |
| `/rewind` | Rewind the conversation and/or the code changes |
| `/model` | Switch models mid-session (Haiku / Sonnet / Opus) |
| `/permissions` | View and edit the allow/deny permission rules |
| `/config` | Open settings |
| `/mcp` | List MCP servers and their connection status in-session |
| `/agents` | List and manage subagents |
| `/hooks` | View and edit registered hooks |
| `/cost` | Show token/cost usage for the session |
| `/bg [prompt]` | Send this session to the background (short for `/background`) |
| `/goal <condition>` / `/goal clear` | Keep working until an evaluator agrees the condition holds; it reads only the conversation, so name visible evidence and add a stop clause |
| `/code-review` | Built-in review of your changes for correctness bugs |
| `/security-review` | Built-in security review of the pending changes on the branch |
| `/dotnet-kit:dotnet-review` | The .NET kit's six failure-mode checks (Section 4); run it beside `/code-review` |
| `/plugin` | Browse, install, and manage plugins and marketplaces |

## Interaction keys

| Key | Does |
|---|---|
| `#` at line start | Append an instruction to CLAUDE.md on the fly |
| `@path/to/file` | Reference a file directly in your prompt (adds it to context) |
| `!` at line start | Run a shell command yourself; output lands in the conversation |
| `Esc` | Interrupt Claude mid-turn |
| `Esc` `Esc` | Jump back to a previous message (rewind picker) |
| `Shift+Tab` | Cycle permission modes — manual → accept edits → **plan** → auto (when available) → manual |

## MCP servers (Section 3)

| Command | Does |
|---|---|
| `claude mcp add <name> ...` | Register an MCP server |
| `claude mcp add --transport http <name> <url> --header "Authorization: Bearer ..."` | Register a remote (HTTP) server with auth |
| `claude mcp list` | List configured servers and connection status |
| `claude mcp get <name>` | Show a server's configuration |
| `claude mcp remove <name>` | Remove a server |

> **GitHub (Lab 3):**
> `claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer ghp_..."`
> then verify with `claude mcp list`.

## The `.claude/` directory at a glance

```text
.claude/
├── rules/        # path-scoped conventions (paths: globs)
├── skills/       # skill FOLDERS, each with a SKILL.md
├── agents/       # subagents — markdown + YAML frontmatter
├── commands/     # custom slash commands (saved prompts)
├── hooks/        # hook scripts
├── settings.json # hook registration, permissions
└── plugins/      # bundled, shareable setups
```
