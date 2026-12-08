---
label: "Lab 5 · Tests & CI/CD"
icon: beaker
order: 1160
tags: [day-2, lab]
---

# Lab 5 — Tests + CI/CD

> **Summary — what this page covers**
> Attendees generate an AI-written test suite for their Day 2 features, then add a GitHub Actions
> workflow that does **both** halves of the outcome: automated **AI code review** on PRs and
> **AI-generated release notes** on tag push — committed. Prioritize the testing half; CI YAML can
> be largely provided as reference.

**Duration: 25 min · Deliverable: AI-generated tests passing + GitHub Actions AI review + release-notes job, committed**

> 🏁 **Starting point:** work from the **`src/c8/BookTracker`** checkpoint (the state after the previous lab). Your deliverable matches the **`src/c9/BookTracker`** reference snapshot; `cd` into `src/c8/BookTracker` to pick up here if you fell behind.

> 📓 **Step-by-step build instructions:** follow the **[Lab Workbook → C9: Tests + CI/CD](../labs-instructions/09-c9-tests-cicd.md)** for the exact commands, file targets, and the checkpoint to reach.

## Part A — Generate tests (≈10 min)

Use Claude Code to generate an xUnit suite for `AgentService` — happy path, a multi-tool run, a tool
error, and a `CancellationToken` path — using **NSubstitute** and the existing patterns in
`BookTracker.Tests`. Then run the **adversarial edge-case prompt** (see
[Section 5](11-section-5-testing-cicd.md)) and add the cases it surfaces. Run `dotnet test` until green.

## Part B — Integration tests with TestContainers (≈stretch)

```bash
dotnet add BookTracker.Tests package Testcontainers.MsSql
dotnet add BookTracker.Tests package Testcontainers.Qdrant
```

Write **one integration test** that exercises the **real SQL Server + Qdrant** stack via
TestContainers — no mocks. Optional if you're short on time.

## Part C — AI code review in GitHub Actions (≈8 min)

Add `.github/workflows/ai-code-review.yml` on a `pull_request` trigger. **Recommended:** use the
official **`anthropics/claude-code-action`** with your `ANTHROPIC_API_KEY` secret — it diffs the PR,
reviews it, and posts the comment for you. *(Prefer this; it handles the plumbing.)* If you'd rather
drive it yourself, run Claude Code **headless in print mode** —
`claude -p "<review prompt>" --model claude-sonnet-5-5` — over the diff and post via `gh pr comment`.
Either way, review for **security / .NET issues / missing error handling / CLAUDE.md violations**.
Frame this workflow as your reusable **review skill** — the same six failure-mode checks shown
with `/dotnet-review` beside the built-in `/code-review` in Day 1 Section 4, now in CI. That's the Day 1 steering
touchpoint; the checks live in the workflow prompt, so you don't need the kit installed.

## Part D — AI-generated release notes (≈7 min)

Add a release-notes job triggered on **tag push**: collect commits since the previous tag, pipe them
to Claude headless (`claude -p`, Sonnet 5.5 to keep CI cheap), and produce notes grouped as **What's New /
Bug Fixes / Breaking Changes / Developer Notes**, attached to the GitHub Release.

```bash
git log ${PREV_TAG}..HEAD --format="%H %s %b" > commits.txt
```

## Checkpoint

- [ ] AI-generated tests pass (`dotnet test`)
- [ ] Edge-case tests added from the adversarial pass
- [ ] CI workflow runs the AI **code review** on a PR
- [ ] Tag push produces AI-generated **release notes**
- [ ] (Stretch) one TestContainers integration test passes
- [ ] Committed to your fork

## Bonus — The Full CI/CD Pipeline

No time pressure. Extend the workflow into a complete pipeline:

- **Build/test gates** — run `dotnet build` and `dotnet test` as required checks before merge.
- **A quality gate** — have the AI review **fail the build on critical findings**, not just comment.
- **Skill-usage logging** — add the `PreToolUse` skill-logging hook from Day 1 so you can see which
  skills your CI actually triggers.
