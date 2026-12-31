---
name: review-loop
description: Run a pull request through Copilot review rounds fully autonomously until Copilot returns a 🟢 or 🔵 verdict, then report back. Use when the user asks for the review loop, Copilot loop or PR loop on a PR, and right after creating a PR or marking a draft ready when Copilot was auto-requested as reviewer. USE FOR: requesting Copilot reviews, assessing findings, fixing or defending them, replying and resolving threads, re-requesting reviews. DO NOT USE FOR: reviews from people, merging PRs.
---

# 🔁 Review loop

Drive a PR through Copilot reviews without the user in the loop: request, wait, handle, repeat, until the verdict is 🟢 or 🔵. Then report.

## 🚦 Trigger

- The user asks for the review loop, Copilot loop or PR loop.
- After creating a PR or marking a draft ready for review, check whether Copilot was requested automatically: `gh pr view <n> --json reviewRequests,reviews`. If it was, that starts the loop. If not, ask the user whether to run it.

## 🔄 Loop

1. **Request** a Copilot review, unless one is already pending. Note the ID of the latest Copilot review and the PR's head SHA first:
   `gh api -X POST repos/<owner>/<repo>/pulls/<n>/requested_reviewers -f 'reviewers[]=copilot-pull-request-reviewer[bot]'`
2. **Wait** for a new review by `copilot-pull-request-reviewer[bot]`, with a higher ID than the noted one. Poll `gh api --paginate repos/<owner>/<repo>/pulls/<n>/reviews` in a background wait (Monitor or an until-loop). Save API quota: first poll after 3 minutes, the next after 2 more, then once a minute. When the review's `commit_id` isn't the PR's current head, go back to step 1.
3. **Read the verdict** from the review body's `### ` heading:

   | Verdict | Next |
   |---|---|
   | 🟡 Changes recommended | Handle findings (step 4), then go back to step 1 |
   | 🔴 any red verdict | Same as 🟡 |
   | 🔵 Needs a closer look | Handle new findings without replying or resolving, then stop |
   | 🟢 Approval recommended | Stop |
   | None of these | Stop and report with a link to the review |

4. **Handle each unresolved Copilot thread**, skipping threads the user already answered or resolved:
   - Verify the claim against the code, docs or schema. A finding can be real while its rationale is wrong.
   - Actionable: fix it, run the tests and pre-commit hooks the repo requires, commit and push. Batch every fix of one round into one commit.
   - Not actionable: keep the code and write a reasoned rebuttal.
   - Reply in the thread with the fixing commit SHA or the rebuttal: `gh api repos/<owner>/<repo>/pulls/<n>/comments/<comment_id>/replies -f body=...`
   - Resolve the thread with the `resolveReviewThread` GraphQL mutation. Thread IDs and first-comment `databaseId`s come from `pullRequest.reviewThreads`.

## ✍️ Replies

- House style applies: outcome only, no em dashes.
- No courtesy towards the bot: no thanks, no "good catch". State what changed and the SHA, or why nothing changed.

## 📋 Report

When the loop stops, report to the user in chat:

- Final verdict and number of rounds.
- Per finding: fixed (SHA) or defended (one-line reason).
- 🔵 findings handled without a reply, and anything left for the user.

## ⚠️ Guardrails

- Never merge the PR.
- Never request reviews from people.
- If the same finding comes back after a rebuttal, or the loop passes 5 rounds, stop and ask the user.
- The first push or signed commit of a session can wait on a YubiKey PIN prompt. Use long timeouts and don't retry.
