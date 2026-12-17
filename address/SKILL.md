---
name: address
description: Address GitHub PR review feedback. Gathers every open comment on a PR (or the given comments), judges whether each holds, proposes the simplest fix or a reply, and acts only on the user's per-item decision.
argument-hint: "<PR or comment URL...> [worktree] [solution]"
disable-model-invocation: true
---

# Address PR review feedback

Input: `$ARGUMENTS`, a PR URL, or one or more comment or review URLs, optionally `worktree` and the solution the user wants.

The user decides every item. Until they answer, the work is read-only: no worktree, no code, no ticket edit, no reply.

## Steps

1. **Fetch.** Pick the API from the URL:
   - A PR URL: all open feedback. Review bodies (`pulls/<n>/reviews`, non-empty `body`), review comments (`pulls/<n>/comments --paginate`), conversation comments (`issues/<n>/comments`). Drop items the PR author already answered (a reply with `in_reply_to_id`) or that only summarise other comments.
   - `#discussion_r<id>`: `pulls/comments/<id>` plus its thread.
   - `#issuecomment-<id>`: `issues/comments/<id>`.
   - `#pullrequestreview-<id>`: `pulls/<n>/reviews/<id>` plus `.../reviews/<id>/comments`.

   Done when every item is listed with its author and link.
2. **Investigate.** Read-only, per item: read the code at the branch tip (`git fetch origin <branch>` then `git show FETCH_HEAD:<path>`), and check the claim against evidence: the code, a test, or real data (GovSpend production MCP for questions about which fields records carry). Find the **simplest fix**: the smallest change that answers the comment. When the risk is very unlikely and the guard is heavy (run tracking for a rare race, a new mechanism for an edge case), the answer is a reply, not a fix. Check **ticket drift**: the comment, or the fix, makes the code differ from the Jira ticket. Done when each item has a verdict backed by something you read or ran.
3. **Present.** One numbered list, each item with:
   - **What they say**, in a line or two, with the link.
   - **Holds?** Yes or no, and the evidence.
   - **Simplest fix**, or the reply when it doesn't hold or isn't worth it.
   - **Ticket**: the exact before/after wording, when there is drift.

   Mark anything you did not verify as unverified. Then ask what to do with each item and stop. The user answers in shorthand ("1. reply X 2. do it"); follow it literally.
4. **Implement** only the agreed fixes. Check out per the `worktree` skill; when the branch is checked out in another slot, work detached at `FETCH_HEAD` and later push with `git push origin HEAD:<branch>`. Run setup, build, and the tests for what changed; a new test should fail on the old code. Format with the repo's formatter. Report the diff and check results, uncommitted.
5. **Ticket.** Apply the agreed before/after edits through the Jira MCP.
6. **Commit, push, reply** on the user's go. Replies are short:
   - A plain fix: "Fixed", then resolve the thread.
   - Anything else: show the draft first. Thank the reviewer when they caught something real. Address reviewers by the name the user gives, or by `@login`.
   - Review comment: `gh api repos/<o>/<r>/pulls/<n>/comments/<id>/replies -f body=...`. Conversation comment: post one new PR comment that answers each point by number. Resolve with the GraphQL `resolveReviewThread` mutation.

## Spark gotchas

- `gh`, `git fetch`/`push`, and tests that start `MongoMemoryServer` fail inside the sandbox; run them with it disabled.
- Format with `./node_modules/.bin/oxfmt <files>`; a global `prettier` rewrites whole files with the wrong style.
- A build error in code the change didn't touch is a stale cache: `yarn build:clean && yarn install && yarn build`.
