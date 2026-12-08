---
name: steward
description: >
  House rules for looking after this repository's pull requests, read by the /ship and /steward
  watch and by hosted PR Steward.
user-invocable: false
disable-model-invocation: true
---

# Looking after a pull request here

The rules live in the `pr` skill's config, so one place holds them. Before the first fix, read
`.claude/skills/pr/pr.config.json` and `.claude/skills/pr/pr.config.md`, and apply the sections
below to every fix you push.

- **Before pushing,** run CI's checks as `.claude/skills/pr/SKILL.md` § Step 4 says, and each
  `## Preflight` command whose condition the fix meets. The watch skips git hooks, so also run on
  the fix what the hooks named under `## Git hooks` would, such as the formatter.
- **If the watch refuses the `activate` prefix** from `pr.config.json`, run the bare command only
  when the shell already has the runtime `activate` would select, such as the Node major `.nvmrc`
  pins. Otherwise push no fix that needs that command, and say on the PR which check you couldn't
  run.
- **A red check:** `## CI` has the usual fix for each check. Never weaken a check to pass it.
  Changing a check is the author's call; `checkBar` in `pr.config.json`, when set, names the doc
  that sets the bar.
- **A review comment:** verify it against the code before acting, as `.claude/skills/pr/SKILL.md` §
  Step 5 says. Fix what holds, and reply with the command output that disproves what doesn't. A fix
  that widens the PR's scope or is a design call goes back to the author.
- **What a fix owes:** answer `## Doc obligations` against it, and follow `## Gotchas`.
- **Files you can't edit:** when a fix or a doc obligation needs a file the watch may not change,
  push the rest and leave a PR comment saying what the author has to change there.
