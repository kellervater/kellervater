---
name: step-back
description: Step back from a finished feature, review the whole changeset with fresh eyes, clean it up without changing behavior, open the pull request and start the review loop. Use when the user says to make this a PR, turn the feature or draft into a real PR, or hand it in for review. USE FOR: the self-review before a PR, finding patchwork, leftovers and duplicates after many iterations, taking a PR out of draft. DO NOT USE FOR: handling Copilot findings (use review-loop), reviewing other people's PRs, performance self-reviews, merging PRs.
---

# 🔭 Step back

Many small iterations leave patchwork that nobody sees from inside the conversation. Review the changeset as a whole, clean it up, then hand it over.

## 🚦 Scope

- "Make this a PR" covers steps 1 to 5, including the reviewer agent, commits, pushes and the review loop.
- Show uncommitted work the user hasn't seen yet before you start, and wait for the go-ahead.
- The changeset is everything between the merge base with the default branch and the working tree.

## 🔧 Steps

### 1. Read with fresh eyes

Start one new agent. Never fork, a fork inherits the conversation. Give it only:

- the repo path, the merge base and one sentence on what the feature is for
- the repo's own rules (`AGENTS.md`, `CLAUDE.md`, `.claude/rules/`) and the house-style skill
- the questions from step 2, and the instruction to change nothing

It reads the changed files in full. Every finding names file, line and what gets easier once it is fixed. "Nothing found" is a valid answer.

### 2. Look for what iterations leave behind

- **Patchwork**: special cases stacked on each other, two representations of one idea, functions that grew a second job.
- **Leftovers**: unused code, parameters, constants and files, comments and docs that describe an earlier state.
- **Duplicates**: search the entire repo, the helper may already exist outside the changeset.
- **Combinations**: use the new parts together, nested and at their limits. Checks that cover each part alone miss what breaks between them.
- **Docs**: README, decision records, indexes and PR body match the code as it is now.

Run the repo's own cleanup skill as part of this step if it has one for these files, such as `model-refactor` in homeracker.

### 3. Sort the findings

Check every finding yourself against the code and against what the user said, decided or tested in this conversation. The user's word and real-world results win over the reviewer.

| Finding | Next |
|---|---|
| Makes the code easier to maintain, provably changes no behavior | Fix it |
| Changes behavior, or the proof is missing | Ask the user |
| Real bug | Reproduce it with a failing test, then show the user the fix |
| Matter of taste, or more code than it saves | Leave it, note why |

### 4. Fix and prove it

- Capture the behavior before the first fix, compare after the last one: tests and outputs, for models the exported geometry of every part.
- Run the repo's full test suite and pre-commit hooks.
- Ask all open questions at once, and wait for the answers before opening the PR.

### 5. Hand over

1. Commit and push. Rebase on the default branch right before opening a new PR, an open draft only when it has conflicts.
2. Open the PR, or update title and body and mark the draft ready. Follow the repo's PR template and the house-style skill.
3. Start the [review-loop](../review-loop/SKILL.md) skill.

## 📋 Report

- Fixed: one line per finding, and how unchanged behavior was proven.
- Left alone on purpose: one line per finding with the reason.
- PR link, and the review loop's report once it stops.

## ⚠️ Guardrails

- One review round. A reviewer that is asked again always finds something.
- Never merge the PR, never request reviews from people.
- Never amend. Force-push only after the rebase in step 5, with `--force-with-lease`.
