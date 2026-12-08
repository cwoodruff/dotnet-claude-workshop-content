---
label: Day 1
icon: home
order: 8
tags: [day-1]
visibility: protected
---

# Day 1 — The Claude Code Track

> **Summary — what this page covers**
> The landing page for Day 1. It sets the goal for the day, shows the full schedule,
> explains the BookTracker through-line, and tells participants how to use these docs.
> Keep this short and motivating — it's the first thing attendees read.

***Day goal:*** *participants leave Day 1 using Claude Code as a genuine daily driver — not a novelty, but a force multiplier they'll open first thing tomorrow morning.*

## Day at a glance

| Time | Session | Format |
|---|---|---|
| 9:00 – 10:30 AM | **Section 1:** Foundations + Claude Code CLI | Lecture + Demo + Lab |
| 10:30 – 10:45 AM | Morning Break | — |
| 10:45 AM – 12:30 PM | **Section 2:** Steering Claude Code — CLAUDE.md, Rules, Skills, Subagents & Hooks | Lecture + Demo + Lab |
| 12:30 – 1:30 PM | Lunch (Lab 2 continues, self-paced) | — |
| 1:30 – 3:15 PM | **Section 3:** IDE Integration + MCP Ecosystem | Lecture + Demo + Lab |
| 3:15 – 3:30 PM | Afternoon Break | — |
| 3:30 – 5:00 PM | **Section 4:** AI in the SDLC | Lecture + Demo + Lab |

## What you'll be able to do (learning outcomes)

By the end of Day 1, you will be able to:

| Outcome | Where it's delivered |
|---|---|
| **Install, configure, and operate Claude Code** from the terminal, **VS Code**, and **JetBrains (Rider/IntelliJ)** | [Before You Begin](01-before-you-begin.md) · [Section 1](03-section-1-foundations.md) (terminal) · [Section 3](07-section-3-ide-mcp.md) (VS Code + JetBrains) · [Command Reference](12-command-reference.md) |
| **Use Claude Code to accelerate** architecture design, code construction, refactoring, testing, and **debugging** | [Section 2](05-section-2-steering.md) (construction via skills/rules) · [Section 4](09-section-4-sdlc.md) (architecture · refactoring · testing · debugging) · [Lab 4](10-lab-4-spec.md) |
| **Explain how LLMs work** — tokens, context windows, turns, grounding — **and apply that to practical integration decisions** | [Section 1](03-section-1-foundations.md) (mechanics → decisions) · [Section 2](05-section-2-steering.md) (context economics → where instructions live) |

## The through-line: BookTracker

Every section of Day 1 builds on a single evolving application: **BookTracker**, an ASP.NET Core 10
Minimal API. You clone it once at the start of the day and improve it across all four labs — adding
steering, integrating MCP, and shipping a new feature spec-first — so each technique lands in a
codebase you already understand. See the [BookTracker](../booktracker.md) page for the app's
architecture and setup.

## How to use these docs

- [Before You Begin](01-before-you-begin.md) — confirm your plan and tools **before 9:00 AM**.
- Each **Section** page has the concepts, demos, and key takeaways.
- Each **Lab** page is the hands-on exercise with a committed deliverable.
- The [Steering Reference Card](11-steering-reference-card.md) and
  [Command Reference](12-command-reference.md) are keepers — print them.
