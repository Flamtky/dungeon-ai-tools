---
name: dungeon-file-pr
description: Write or update pull request titles and descriptions for Dungeon-CampusMinden/Dungeon, including forks and worktrees. Use for both draft text and authorized publication.
---

# Dungeon pull requests

Use the project's own PR rules. Skip `file-pr` and `leaving-pr-comments`
here, including for follow-up edits and comments.

1. Read `CONTRIBUTING.md` and sample the user's recent comparable PRs.
   Check the linked issue and the actual diff against the target branch.
   Match the user's structure, voice and level of detail.
2. Write a precise English title and a German description. Describe the
   resulting behavior. Include earlier behavior only when it clarifies the
   outcome. Omit non-changes and exclusions. Preserve unrelated text on edits.
3. Include failing project checks and blockers. Omit successful local Gradle
   tasks and tests unless the user asks for verification details. Never add
   AI, model or authorship notices, tooling commentary or attribution trailers.
4. For wording requests, return the text only. For authorized publication,
   check the target repository and reuse the matching PR. Assign the user
   to their new PR. Honor the calling workflow's draft decision. Keep a draft
   until `ready-check` passes and the user explicitly approves Ready or
   requests `full-send`. An edit to the text alone keeps the existing state.
   Confirm the PR link and state and return control to the caller.
