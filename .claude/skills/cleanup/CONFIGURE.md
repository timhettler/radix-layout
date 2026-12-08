# Configure the cleanup skill

Writes `cleanup.config.json` beside `SKILL.md`. Detect the values, ask only about what detection
didn't settle, and write it. An existing config keeps each key below that it has, unless the user
asks to start over: detect only the rest, and write the keys in the order shown.

```bash
git remote -v                                        # github.com → gh; GitLab → glab
git symbolic-ref --short refs/remotes/origin/HEAD    # base branch, minus `origin/`
git ls-remote --symref origin HEAD                   # if the line above fails
git worktree list                                    # where worktrees live
ls .claude/skills/                                   # a skill that reaches the ticket tracker
```

`ticketSkill` is the skill the tech-plan config's `tickets.skill` names, such as `jira`, or `null`
when there's no tracker or it needs no skill.

```json
{
  "forge": "github | gitlab",
  "baseBranch": "main",
  "worktreeRoot": ".claude/worktrees/",
  "ticketSkill": "<skill that moves tickets, or null>"
}
```

Show the user the config, then return to `SKILL.md` § 1.

## Porting

Never hardcode a repository value in `SKILL.md`; it belongs in `cleanup.config.json`. To port, copy
this directory without the config and run it.
