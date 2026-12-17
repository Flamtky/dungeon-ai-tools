---
name: ready-check
description: Validate a branch before its PR goes ready for review, with a change ledger that justifies every part of the diff and an independent minimal-diff pass. Use before a PR goes ready for review where the user's or the project's instructions require it, or when the user asks whether a diff is all necessary.
---

# Ready check

Use automatic mode when preparing a PR under `full-send` or when the project or user authorizes applying fixes. Otherwise report proposals only. Approval to mark a PR ready is separate. For a question or read-only review, use existing results and local refs instead of running checks or fetching. Report gaps and proposals without applying changes or publishing.

## 1. Confirm the pipeline is green

Read the CI workflows (`.github/workflows/`) and run locally every check they run for the modules the branch touches: linters and style checks such as Checkstyle, formatter checks, build, and tests. Use each project's own commands, on the OS that holds the checkout. Record failures and distinguish regressions from pre-existing failures.

Done when every relevant CI check has run locally and is green, or each red check is listed with its output.

## 2. Pin the base and the requirements

1. `git fetch origin`, then base = `git merge-base <target> HEAD`. `<target>` is the base the user names, as given; else the PR's base branch as `origin/<branch>`; without a PR, the branch this one stacks on (`gh stack view`, else the branch it was created from); else `origin/<default>`. A stale local default branch is the classic way to review code that is already merged.
2. Diff = `git diff <base>...HEAD`. If the worktree is dirty, include those changes and say so.
3. Requirements: the linked issue (PR body, commit messages, branch name; fetch it with `gh`), the PR description, and the task from the conversation. Ask the user when none exists.

Done when you have the base SHA, `git diff --stat`, and a numbered requirement list.

## 3. Build the change ledger

Group the diff into **change units**: one logical change each, possibly spanning files. For every unit record:

- what it does, and its +/− lines
- the requirement it serves (quote it), or the unit it supports
- verdict: **needed** (a requirement demands it), **supporting** (a needed unit depends on it), **optional** (everything works without it)

Then fill these lists, each entry with its reason, or "none":

- new files
- new dependencies and build plugins
- new or changed public API
- new abstractions: types, interfaces, wrappers, hooks, settings
- new or changed tests
- changes outside the feature's area, formatter-only changes included

Done when every hunk belongs to exactly one unit: the units' line counts add up to the diff stat.

## 4. Minimal-diff pass

Follow the user's review size and model rules. Reuse reviews of the same diff that already covered simplification. Request only the missing review work. If the user specifies no reviewers, look at what is installed (`codex --version`, `claude --version`, under T3 Code `orchestrator_capabilities`) and take one model of another provider; with your own provider alone, a fresh subagent on its strongest other model, or on your own model when it offers no other.

For any missing review, delegate a read-only pass to each selected reviewer through T3 `delegate_task`, the CLI (`codex exec`, `claude -p`), or your own subagent tool. Give each the base, the diff command, the requirements, and your ledger. Their one question:

> What can be removed or simplified while every requirement still holds? For each proposal, show the smaller alternative (exact deletion or code) and the lines saved. Contest any ledger verdict you disagree with.

If quota or an outage blocks a reviewer, or no route here can start it, continue with the remaining ones; with none left, use a fresh subagent on a model you can still call; when none can run, report the missing review and keep the PR from going ready. In a `full-send` run, follow its quota rule instead.

Check each proposal against the code yourself and mark it **accept** or **reject**, with a reason when you reject.

Done when every proposal carries a mark.

## 5. Apply and verify

In automatic mode, fix regressions from this change and apply the cuts you accepted. Preserve intended behavior and unrelated work. For product decisions in a `full-send` run, follow that skill's decision rules. Otherwise leave decisions outside the agreed scope unresolved. Rerun affected checks after edits, recheck functional fixes under the user's review rules, and refresh screenshots for visual changes. Update the ledger and diff stat for the final head. Keep a blocked PR in draft.

## 6. Report and hand off

Show the user:

- base SHA and diff stat
- the ledger as a table: unit | +/− | requirement | verdict
- the final check results and any unresolved blockers, following project reporting rules
- the fixed lists from step 3
- the models that reviewed, then the accepted cuts with lines saved; rejected proposals in one line each

For a standalone review, stop after the report. When preparing a PR, follow the project's readiness rules. In a `full-send` run, return the results to that skill for publication. For a draft-only request, hand off the draft without asking to mark it ready. Otherwise, when explicit approval is still required, open or update the draft if publication is authorized. Ask for approval once all blockers are resolved. Before marking ready, verify the approved diff still matches the PR and the checks cover its current head. Never mark a PR ready with unresolved blockers or failing required checks.
