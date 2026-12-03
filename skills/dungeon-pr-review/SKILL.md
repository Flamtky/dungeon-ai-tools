---
name: dungeon-pr-review
description: Review workflow for pull requests in the Dungeon repo (Dungeon-CampusMinden/Dungeon): local review, optional second passes by other models, GitHub review draft in the user's style, posted only on request, re-reviews after updates. Use whenever the user requests a review of a Dungeon PR, e.g. "review PR 3255", "lokaler review von pr …", "guck dir den PR an", or attaches a PR reference and asks for findings.
---

# Dungeon PR review

The review stays read-only until the user explicitly asks to post it; the one exception is the approval that ends a re-review under the conditions in step 7. Read-only means no change to tracked files or to GitHub; running the tests or the game is part of the review. The user's own observations come first: answer each one, then add findings of your own.

## 1. Load the PR without touching any checkout

```sh
gh pr view <N> --json title,body,headRefName,baseRefName,headRefOid,state,files,comments,reviews,closingIssuesReferences
gh api --paginate repos/Dungeon-CampusMinden/Dungeon/pulls/<N>/comments
git fetch origin +pull/<N>/head:pr-<N> master
git merge-base origin/master pr-<N>
git diff <base> pr-<N>
```

`<base>` is the SHA that `git merge-base` prints. Read the linked issue (`gh issue view <number> --json title,body,comments`) and the existing review threads before your own pass. Read files at PR head with `git show pr-<N>:<path>` and at the base with `git show <base>:<path>`. Never check the PR out in the user's working tree or worktree; the branch there may be renamed or in use.

## 2. Start the second passes in the background

Other reviewers check the PR alongside you, each independently; a listed reviewer on your own model runs too. Take the reviewers from the user's instructions: every reviewer they name for reviews, however many they list, each with its provider, model, and effort; where they name none, one model of another provider from the row for critical reviews in their model table. This step needs T3 Code and at least one reviewer; without either, skip it and say in the report that the review had one pass. Start every reviewer right away through the T3 MCP (`delegate_task`), not a CLI, and do your own pass (step 3) while they work:

```json
{
  "title": "PR <N> review <model>",
  "role": "review",
  "mode": "async",
  "clientRequestId": "pr<N>-review-<model>-<round>",
  "target": {"providerInstanceId": "<provider>", "model": "<model>",
             "options": {"<effort option>": "<effort>"}},
  "task": "<prompt>"
}
```

`orchestrator_capabilities` names each provider's models and its effort option. Keep each returned `taskId`. Each completion wakes this thread, so end the turn instead of polling; read each result with `task_status`. When quota or an outage blocks a reviewer, or no provider here can start it, follow the quota rule in the user's instructions, else continue with the rest; when none finishes, say in the report that the review had one pass. Each further round starts every reviewer again, each with a new `clientRequestId`.

The prompt contains: PR number, base SHA and `pr-<N>` ref with the `git diff` / `git show` commands, the PR intent from its description, each of the user's points with the request to judge it (agree/disagree, why, cleaner alternative in this codebase, and whether the code already existed at `<base>`), your own suspicions as a checklist, and the rules: no change to tracked files or to GitHub, only report findings verified in code or in the running game, each with file:line, concrete failure scenario, and severity; skip style nits; answer in German, concisely. The prompt also tells each reviewer that it may start the game at any time to check a finding (the paragraph "Check in the running game" in step 3, copied in).

## 3. Do your own pass

- For each user point: find out *why* the code is there (which bug it prevents) before agreeing it should go. Then show what removing it would break and what the clean replacement looks like.
- Check `git show <base>:<path>` to tell new code from code the PR only moved or re-indented. Mark pre-existing issues as such.
- Trace cross-cutting paths end to end: input handling (`InputManager` → stage listeners → `InputSystem` callbacks), dialog ownership (local entity vs. synced hero) and `DialogCallbackResolver` routing, client vs. server authority.
- Check these lenses: changes the feature does not need, needless complexity or abstraction, existing APIs and patterns left unused (`DungeonLogger`, existing assets and components), fully qualified class names instead of imports, nullable public returns instead of `Optional`, and tests beyond the central behaviour of the change: a test whose assertion another test already covers, a further input for the same branch, an edge case the change does not create, bulk checks of content. Name the tests that can go and the ones that carry the change, and the central behaviour the change introduces that no test covers.
- When a conclusion depends on library behaviour, read the library source instead of guessing. libGDX sources live in `~/.gradle/caches/modules-2/files-2.1/com.badlogicgames.gdx/gdx/<version>/*/gdx-<version>-sources.jar`.

**Check in the running game.** When a finding or a doubt is about what the player sees or how the game behaves (rendered text and glyphs, layout, a dialog or menu flow, an interaction, multiplayer sync), play it instead of inferring it from code. The `dungeon-play` skill starts the game on a virtual display and answers in text and screenshots; its `start` builds from the current directory, so run it in a detached worktree of the PR head (`git worktree add --detach <path> pr-<N>`). Stop the game and remove the worktree (`git worktree remove --force <path>`) before your final reply.

## 4. Merge and report

Verify each second-pass finding yourself, in code or in the running game; drop what you cannot confirm, or label it unproven. Report in German:

- the answer to each user point (one short section each),
- remaining findings as a table with P1–P3 and the reviewers who raised each, pre-existing issues marked,
- dropped second-pass findings, one line each with the reason,
- what was checked and found fine, in one line,
- what you checked in the running game, with the screenshot where the look is the finding, and which findings rest on reading code alone.

Done when every user point has an answer and every finding is verified or labelled.

## 5. Draft the GitHub review

Only the findings the user marks as relevant go in; when the user asks for the draft without marking any, every verified finding the PR introduces that needs a change or an answer from the author goes in, and your report names the ones you left out. Write the draft outside every checkout (`~/.t3/worktrees/Dungeon/review-pr-<N>.md` under T3 Code, else the system temp folder), in this format (the payload script parses it):

````md
# Review-Entwurf PR #<N> – <Titel>

**Status:** Request changes

**Body:**

Ein paar Punkte habe ich gefunden, vor allem beim ESC-Handling.

---

**`game/src/.../InputManager.java:75-81`**

Kommentartext …

```suggestion
            return oldProcessor != null && oldProcessor.keyDown(keycode);
```
````

Line numbers are PR-head lines (`git show pr-<N>:<path> | grep -n`). A `suggestion` replaces exactly the commented range, so span every line it rewrites. File-level comments are not possible in a review payload; anchor those to the class declaration line.

The status is the verdict of a requested reviewer:

- `Request changes` when the draft holds at least one comment. Required fixes, opinions, and questions all count: each asks the author for a change or an answer.
- `Approve` when nothing needs the author's attention. A point too unimportant to need an answer stays out of the review, so an approval has no comments, no body, and no draft.

When the user is neither requested as a reviewer nor an earlier reviewer of the PR (`gh pr view <N> --json reviewRequests,reviews`), the review is an opinion without a verdict: `Comment`, whatever it holds.

### Review style

The draft goes out under the user's account, so it reads like the user's own reviews. When `STYLE.local.md` exists in this skill folder, follow it. Otherwise read the user's past reviews (`<login>` from `gh api user --jq .login`) and match their language, length, and tone; when they have none, ask the user for the language and tone:

```sh
gh api graphql -f q='repo:Dungeon-CampusMinden/Dungeon is:pr reviewed-by:<login> -author:app/dependabot' -f login='<login>' -f query='query($q:String!,$login:String!){ search(query:$q, type:ISSUE, first:20){ nodes{ ... on PullRequest{ number reviews(author:$login, first:5){ nodes{ state body comments(first:20){ nodes{ path line body } } } } } } } }'
```

## 6. Post (only when the user asks)

Build the payload with [`scripts/build_review_payload.py`](scripts/build_review_payload.py) from this skill folder (`python3` on Linux and macOS), writing it to a temporary file:

```sh
python <skill folder>/scripts/build_review_payload.py \
  <draft.md> <headRefOid> <EVENT> <payload.json>
gh api -X POST repos/Dungeon-CampusMinden/Dungeon/pulls/<N>/reviews --input <payload.json>
```

`<EVENT>` is the draft's status: `REQUEST_CHANGES` or `COMMENT`. An approval has no draft: `gh api -X POST repos/Dungeon-CampusMinden/Dungeon/pulls/<N>/reviews -f event=APPROVE -f commit_id=<headRefOid>`. Afterwards, under T3 Code, link the PR to the thread with `link_pull_request`, and report the review URL.

When you post (this step or an approval in step 7), correct what the PR title or description states wrongly, such as a change the diff does not make or a file, name, or number that is off: edit only those words with `gh pr edit <N> --title <title>` or `--body-file <file>`, keep them out of the review, and name each edit in your report. Gaps, things the description leaves out, stay as the author wrote them.

## 7. Re-review after updates

Review only what changed since your last review. The last reviewed SHA is the head of your previous round: after a posted round, the `commit_id` of your last review that is more than a bare thread reply, which shows as `COMMENTED` with body length 0 (`gh api --paginate repos/Dungeon-CampusMinden/Dungeon/pulls/<N>/reviews --jq '.[] | [.user.login, .state, (.body | length), .commit_id] | @tsv'`); after a round that stayed local, `git rev-parse pr-<N>` before the fetch. Run `git fetch origin +pull/<N>/head:pr-<N>`, then `git log <last reviewed SHA>..pr-<N>` and `git diff <last reviewed SHA> pr-<N>`. When the PR was rebased since (`git merge-base --is-ancestor <last reviewed SHA> pr-<N>` fails), fetch that SHA (`git fetch origin <sha>`) and compare with `git range-diff <old base>..<last reviewed SHA> <base>..pr-<N>`, where `<old base>` is `git merge-base origin/master <last reviewed SHA>`. Check every new commit, and that each earlier point is fixed or answered. Report in German, as in step 4.

Approve with an empty body when all of these hold: the user asked for this re-review and did not limit it to looking or reporting (e.g. „schau nur drüber“, „nur lokal“), the PR is still open (`gh pr view <N> --json state`), your previous round is posted on GitHub, every point from it is fixed or answered in a way you accept, and this round brings no finding, verified or unproven. Otherwise report and wait. Merge (squash) only when the user asks and the required checks are green.
