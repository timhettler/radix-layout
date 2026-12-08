# Configure the review skill

Writes `review.config.json` beside `SKILL.md`. Detect first, ask second. An existing config keeps
each key below that it has, unless the user asks to start over: detect and ask only the rest, and
write keys in the order shown. Where `.claude/skills/pr/pr.config.json` still has a `review` block,
from before this skill had its own config, its keys win over any init rendered here: copy them in,
then delete the block. The reviewer agents below are files, set up either way.

```bash
git symbolic-ref --short refs/remotes/origin/HEAD   # base branch
ls .github/ .claude/agents/                         # workflows, reviewer agents
```

Read the CI workflows and the agent instructions for which paths hold checks, guards, gates or
generators. Ask one question per decision detection didn't settle. Then write `review.config.json`:

```json
{
  "baseBranch": "main",
  "codeReview": "high",
  "copilot": { "botId": "<BOT_… node id>", "login": "copilot-pull-request-reviewer" },
  "skipWhenOnly": ["<paths that don't earn a review>"],
  "adversarialAgent": "adversarial-reviewer",
  "adversarialWhenAny": ["<paths holding checks, guards, gates or generators>"],
  "editorialAgent": "editorial-reviewer",
  "editorialWhenAny": ["**"]
}
```

`codeReview` is the effort level the built-in `/code-review` runs at, `low` to `xhigh`; `null` skips
`/code-review`. Never set `max` or `ultra` unless the user asks, since they start many reviewer
subagents.

Ask whether this repository requests Copilot reviews, whatever detection found. If not, set
`copilot` to `null`.

`editorialWhenAny` defaults to `["**"]`, which runs the editorial reviewer on every change. Narrow
it only if the user asks.

Every repository gets an adversarial and an editorial reviewer. Install each template from this
skill's directory that `.claude/agents/` doesn't already have:

```bash
mkdir -p .claude/agents
for a in adversarial-reviewer editorial-reviewer; do
  test -e .claude/agents/$a.md || cp .claude/skills/review/agents/$a.md .claude/agents/
done
```

In the adversarial reviewer, fill `## Verification setup in this repo` from what you detected (the
runtime activation prefix, commands that need to run outside the sandbox), but only what the repo's
agent instructions don't already say, and not which `gh` account to use. In the editorial reviewer,
fill `## Writing standard in this repo` with the docs `AGENTS.md` § Writing links to, such as a
code-comments guideline, and name them rather than copying their rules. The reviewer checks against
§ Writing, so without one it only checks for claims that drifted from the code: suggest the user run
`writing-setup`. Leave each agent's "clusters" section empty for later runs to fill, and delete each
leading comment. An agent that already exists is the repository's; leave it.

Show the user every file you wrote, then return to `SKILL.md` § 1.

## Porting

Never hardcode a repository path, command or convention in `SKILL.md`; it belongs in
`review.config.json`. To port, copy this directory without `review.config.json` and run it;
`agents/` ships with it as the reviewer templates.

When a run finds a repository-specific miss shape, add it to the installed agent's
`## Where misses cluster in this repo`, or for the editorial reviewer
`## Where bloat clusters in this repo`. A shape that would hold in any repository belongs in the
template under `agents/` here, and in each installed copy's general list.
