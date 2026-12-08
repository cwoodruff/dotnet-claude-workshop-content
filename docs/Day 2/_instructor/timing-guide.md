# Day 2 — Instructor Timing Guide

> Instructor-only (excluded from the build via the `_instructor/` prefix).

> **Summary — what this page covers**
> The clock-time run sheet with status checks. **Changed for December 2026 (issue #50):** lunch is
> 53 minutes (12:00–12:53) so Section 6 can grow by 7 minutes for the effort dial (+2, Block 6A)
> and SDK traces (+5, Block 6B). Every block from Section 3 to the start of Section 6 runs 7 minutes
> earlier; Section 6 still ends at 5:00. Tell the room before lunch that the restart is **12:53**.

## Schedule

| Time | Session | Status check |
|---|---|---|
| 9:00 – 10:30 | Section 1: C# SDK | Everyone has an API key + working call by ~9:20 |
| 10:30 – 10:45 | Break | — |
| 10:45 – 12:00 | Section 2: Streaming & Tools | Streaming visible; agent loop fires 2+ tools |
| 12:00 – 12:53 | Lunch | Pull `qdrant/qdrant`; verify Docker |
| 12:53 – 2:08 | Section 3: RAG | Qdrant up; embeddings flowing (OpenAI or Ollama) |
| 2:08 – 3:08 | Section 4: MCP in C# | Server connects to Claude Code |
| 3:08 – 3:23 | Break | — |
| 3:23 – 4:08 | Section 5: Testing + CI/CD | Tests green; CI review comments on a PR |
| 4:08 – 5:00 | Section 6: Responsible AI | Discussion; prompt-injection demo lands |

## December 2026 changes inside sections

| Section | Change | Minutes |
|---|---|---|
| 2 | Block 2C thinking and effort: 20 → 8 | −12 |
| 2 | Lab 2 Part C, the Tool Runner pass (moved from Block 2C) | +10 |
| 2 | Structured outputs slide | +2 |
| 2 | Managed Agents build-vs-buy slide | +2 |
| 2 | **Net** | **+2, not yet paid** |
| 4 | MRTR confirmation replaces the plain write tool in Lab 4 Part B | 0 |
| 6 | Effort dial (Block 6A, 20 → 22) | +2 |
| 6 | SDK traces (Block 6B, 15 → 20) | +5 |
| 6 | **Net**, paid by the shorter lunch | **0** |

Section 2 is 2 minutes over as built. The smallest fix is Lab 2 Part C at 8 minutes instead of 10.

## Two added slides (July, no retiming)

- **Section 5, Block 5B:** +1 slide — frame the CI review as a *code quality & review* skill
  category; mention the `PreToolUse` skill-usage logging hook. Fits the existing 25-min block.
- **Section 6, Block 6B:** +1 slide — deterministic guardrails / managed settings as org-wide
  enforcement, bridging to the governance framework. Fits Block 6B (20 min from December).
