# Dungeon AI tools

Agent instructions and skills for working on
[Dungeon-CampusMinden/Dungeon](https://github.com/Dungeon-CampusMinden/Dungeon) with coding
agents such as Claude Code and Codex. The files stay in this repository and are linked to the
places where the agents look for them, so `git pull` here is the whole update.

## Contents

| Path | What it is | Linked to |
| --- | --- | --- |
| `dungeon/AGENTS.md` | Repository rules for agents | `<Dungeon>/AGENTS.md` |
| `dungeon/wizard/AGENTS.md` | Rules for Wizard and Foundation-runtime work | `<Dungeon>/wizard/AGENTS.md` |
| `skills/dungeon-play` | Play the game in a background window on Windows: input, state as text, screenshots, video | `<Dungeon>/.claude/skills`, `<Dungeon>/.agents/skills` |
| `skills/dungeon-play-linux` | The same on Linux on a virtual display, out of sight and silent, with a live window on request; uses the in-game hook of `skills/dungeon-play` | the same, as `dungeon-play` |
| `skills/dungeon-file-pr` | Write and update Dungeon PR titles and descriptions | `<Dungeon>/.claude/skills`, `<Dungeon>/.agents/skills` |
| `skills/dungeon-pr-review` | Review workflow for Dungeon pull requests | `<Dungeon>/.claude/skills`, `<Dungeon>/.agents/skills` |
| `skills/dungeon-dependabot` | Merge workflow for Dependabot pull requests, for maintainers | `<Dungeon>/.claude/skills`, `<Dungeon>/.agents/skills` |
| `skills/ready-check` | Check the local pipeline and diff, then apply verified fixes and simplifications during PR preparation | skill folder |
| `skills/full-send` | Take an issue, bug, or feature to a merged PR on its own | skill folder |
| `skills/babysit` | Keep a pull request moving until it merges | skill folder |
| `skills/gh-stack` | Decide on and manage stacked pull requests with `gh stack` | skill folder |

The four workflow skills at the end are not specific to Dungeon. `full-send` also calls `grilling`,
`diagnosing-bugs`, and `council`; install the first two from [mattpocock/skills](https://github.com/mattpocock/skills),
which also has `writing-for-agents` for editing the skills here, and `council` from
[t3dotgg/tstack](https://github.com/t3dotgg/tstack).

## Install

Clone this repository next to your Dungeon checkout and run the script for your platform:

```powershell
./install.ps1 -Dungeon D:\Repos\Dungeon
```

```bash
./install.sh ~/repos/Dungeon
```

- The `dungeon-*` skills go into the checkout, to `.claude/skills` for Claude Code and
  `.agents/skills` for Codex, so agents see them only while working there.
- The other skills go to `~/.claude/skills` by default. Name other or further folders with
  `-SkillDirs` / `--skill-dirs`, for example `~/.agents/skills` for Codex.
- `-Skills` / `--skills` limits the installation to the skills you name.
- The linked files are added to the checkout's `.git/info/exclude`.
- Whatever already sits where a link belongs moves to `.backup/` in this repository.
- On Windows the file links need Developer Mode or an elevated shell.

Run the script again when a pull brings new files. A new Git worktree of Dungeon does not
contain the linked files; run the script with the worktree's path to link them there.

## Requirements

- `dungeon-play` on Windows: PowerShell 7, the JDK Dungeon builds with, `ffmpeg` for video, and
  `~/.local/bin` on `PATH`.
- `dungeon-play` on Linux: `Xvfb`, `xauth`, `mcookie`, `xdotool`, `ffmpeg`, the JDK Dungeon builds with, and
  `~/.local/bin` on `PATH`.
  `start` prints what draws the game. Where it names the GPU on `Xvfb`, nothing more is needed.
  Where it names software rendering, install `weston` and `Xwayland`: with a GPU render node
  (`/dev/dri/renderD*`) the user may open, games then draw on the GPU.
  The live window of `dungeon-play view` needs a desktop and `ffplay`.
- `dungeon-play` has no macOS driver; on a Mac, `install.sh` leaves it out.
- `dungeon-file-pr`, `dungeon-pr-review` and `dungeon-dependabot`: an authenticated `gh`.
- `ready-check`, `full-send`, `babysit`, `gh-stack`: an authenticated `gh`, for `gh-stack` with the
  `gh stack` extension.

## Models

The skills name no models. They read them from your own agent instructions
(`~/.codex/AGENTS.md`, `~/.claude/CLAUDE.md`): the reviewers you name for reviews (as many as you
list), your model table, and the model for threads that `full-send` launches on another machine. Without reviewers,
`ready-check` and `full-send` pick from what is installed (another provider's model, or a subagent of
your own provider), and `dungeon-pr-review` takes another provider's model from the row for
reviews; without that row, or without T3 Code, it skips its second passes. Follow the selected review workflow's fallback rules.
If a required review is still missing, keep the PR in draft.

## Private additions

Rules and tools that are yours alone stay out of this repository. Keep them in a private
folder with the same layout and pass it as `-Overlay` / `--overlay`:

```text
my-dungeon-tools/
├─ dungeon/AGENTS.local.md                    linked beside AGENTS.md, which tells agents to read it
└─ skills/
   ├─ dungeon-pr-review/STYLE.local.md        linked into the shared skill: your review style
   └─ my-own-skill/                           not a shared skill: linked as a skill of its own
```

Name files that land inside a shared skill `*.local.*`; this repository ignores that pattern.
