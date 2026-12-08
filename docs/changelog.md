---
visibility: protected
label: Changelog
icon: history
order: 2400
tags: [changelog]
---

# Changelog

> **Summary — what this page covers**
> What's changed in the workshop, by version. Keep entries short — three to five lines — and date
> them. The audience is past attendees coming back to refresh, and you, six months from now,
> trying to remember what you fixed when. Newest entries on top.

## v1.1 — December 8–9, 2026 · Live! 360 (virtual)

**Same two days, rebuilt for current tools.** Install is the native Claude Code installer plus the
.NET 10 SDK, nothing else; hooks are C# files run with `dotnet run`. CI installs a pinned
Claude Code from npm with lifecycle scripts off.

- **Day 1:** the permission ladder (Plan, Manual, Accept edits, Auto, Bypass) beside hooks; Agent
  View, background sessions and `/goal` replace async subagents; the .NET kit ships as the
  `dotnet-kit` plugin; `/dotnet-review` is shown beside the built-in `/code-review`.
- **Day 2:** SDK 13 with adaptive thinking and effort, the Tool Runner in Lab 2, structured outputs,
  MRTR confirmation before MCP writes, OpenTelemetry traces from the SDK, and a Managed Agents
  build-vs-buy slide. Lunch is 53 minutes so Section 6 can grow.
- Verified facts as of November 27, 2026: Anthropic C# SDK **13.14.0** · ModelContextProtocol C#
  SDK **2.4.0** (MCP spec 2026-07-28) · Claude Code **2.1.332**, native install on laptops, npm in CI · models: Opus 5.5
  for the app and judgment work, Sonnet 5.5 for CI review and mechanical subagents.

## v1.0 — July 9–10, 2026 · Visual Studio LIVE!

**Initial public delivery.** Two days, six sections per day, BookTracker as the through-line.

- **Day 1, Section 2** restructured as **Steering Claude Code** — adds **Rules** as a first-class
  topic; corrects skills to **folders** (with `SKILL.md`); corrects subagents to **`.md` with
  YAML frontmatter** (not `.yaml` files); reframes "Never do X" as a job for **hooks,
  permissions, and managed settings** — not CLAUDE.md.
- **Day 1, Section 4** adds **debugging from a stack trace** as a first-class topic and Lab 4 step.
- **Day 2, Section 5** Lab 5 promotes **AI-generated release notes** from a bonus to a first-class
  step alongside the GitHub Actions code-review workflow.
- **Day 2, Section 3** documents a **free/local embedding path** (Ollama + `nomic-embed-text`)
  alongside the OpenAI default.
- Verified facts as of June 2026: Anthropic C# SDK **v12.x** · ModelContextProtocol C# SDK **v2.0
  preview (`2.0.0-preview.1`)** · MCP transport is **Streamable HTTP** (not HTTP+SSE) · MCP donated to the **Agentic AI
  Foundation** under the Linux Foundation (Dec 2025) · Current model lineup: Opus 4.8, Sonnet
  4.6, Haiku 4.5.

---

<!--
Add new entries above this line as you iterate. Format:

## vX.Y — Month D, YYYY · Event/Reason

- One-line bullets. What changed and why. Link to the page when relevant.
-->
