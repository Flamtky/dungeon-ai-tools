---
name: ready-check
description: Validate a branch before its PR goes ready for review, with a change ledger that justifies every part of the diff and an independent minimal-diff pass. Use before a PR goes ready for review where the user's or the project's instructions require it, or when the user asks whether a diff is all necessary.
---

# Ready check

Use automatic mode when preparing a PR under `full-stop` or `full-send`, or when the project or user authorizes applying fixes. Otherwise report proposals only. Approval to mark a PR ready is separate. For a question or read-only review, use existing results and local refs instead of running checks or fetching. Report gaps and proposals without applying changes or publishing.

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

Use the user's review policy. Use `council` when required, including for large or risky changes, skill changes and `full-send`. For small reviews, use `review-loop` when configured. Reuse reviews that already covered the same diff and request only missing work. Apply the selected workflow's provider and fallback rules. A `full-send` run uses its own quota rule.

Only when the user has no review policy, choose a read-only reviewer from another provider or, if unavailable, a fresh subagent on the current provider. If any required review is missing after the workflow's fallback rules, report the gap and keep the PR in draft.

Give reviewers the base, diff command, requirements and ledger. Ask which changes can be removed or simplified without losing a requirement, what the smaller alternative is, and which ledger verdicts they dispute.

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

For a standalone review, stop after the report. When called by `full-stop` or `full-send`, return the verified head, check results, changes and blockers to that workflow. It owns publication and any Ready approval. Never mark a PR ready with unresolved blockers or failing required checks.
