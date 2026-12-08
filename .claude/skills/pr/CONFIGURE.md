# Configure the pr skill

Writes `pr.config.json` and `pr.config.md` beside `SKILL.md`. Detect first, ask second. An existing
config keeps each key below that it has, and each heading with its section, unless the user asks to
start over: detect and ask only the rest, and write keys and headings in the order shown. The PR
template and watch rules below are files, set up either way.

```bash
git remote -v                                       # not GitHub? stop: use the repository's MR skill
git symbolic-ref --short refs/remotes/origin/HEAD   # base branch
ls .github/ .husky/ .claude/skills/                 # hooks, sibling skills
ls commitlint.config.* lint-staged.config.* 2>/dev/null; grep -n '"lint-staged"\|"commitlint"' package.json
t='^(\.github/|docs/)?pull_request_template(\.(md|txt)|/[^/]+\.md)$' # where GitHub reads PR templates
git ls-files | grep -iE "$t"                                          # this repository's
gh api 'repos/<owner>/.github/git/trees/HEAD?recursive=1' --jq '.tree[].path' 2>/dev/null |
  grep -iE "$t"                                                       # the owner's default
```

Read the CI workflows, the contributor guide, and the agent instructions for what a branch must ship
with. Ask one question per decision detection didn't settle. Then write `pr.config.json`:

```json
{
  "baseBranch": "main",
  "template": "<path to the PR template>",
  "activate": "<runtime prefix, or null>",
  "planSkill": "<skill that owns plans, or null>",
  "worktreeSkill": "<skill for worktrees, or null>",
  "lessons": "<directory for durable lessons, or null>",
  "checkBar": "<doc that sets the bar for changing a check, or null>",
  "reviewSkill": "<skill that reviews the PR, or null>"
}
```

And `pr.config.md`, with these headings in this order; leave a section empty rather than dropping
its heading:

- `## Preflight` — only what no hook or CI check covers, each command with when to run it. Step 4
  runs CI's checks before the push.
- `## Commit convention` — the message format and subject rules.
- `## Git hooks` — where the hooks and their configs live, which checks run only in a hook, not in
  CI, and what committing needs, such as running outside the sandbox.
- `## Doc obligations` — questions to answer against the diff, each with where the answer goes.
- `## CI` — the workflows a PR runs, whether any check is required, the usual fix per check, and any
  check that can't run locally because it needs a service, a secret or another OS.
- `## Gotchas` — anything else, one bold-led bullet each. Leave out what belongs to the machine,
  such as which `gh` account to use or how to push as it: the user's own instructions hold that.

Point at a hook or workflow file rather than listing what it runs. The skill reads the file when it
needs to know, and a copy goes stale with the next change to it.

**Prefer a hook to a preflight.** A check whose condition is a path belongs in a hook that derives
the condition from the changed files, not in `## Preflight` for the agent to judge. Where a check
the branch needs has no hook, propose one to the user as its own change rather than adding it here.
Where a hook or preflight check doesn't also run in CI, tell the user it is advisory: anyone can
skip a hook, so only CI enforces a check. Don't write a CI workflow from here.

Every repository gets a PR template. If neither search finds one, copy
`templates/pull_request_template.md` from this skill's directory to
`.github/pull_request_template.md`. Tailor its comments to the commit convention and to `AGENTS.md`
§ Writing if there is one, and set `template` to its path. If only the owner's `.github` repository
has one, GitHub already applies it, and a repository template would replace it for every PR: ask
before adding one. If the user keeps the owner's, set `template` to `null` and name its URL under
`## Gotchas`. If the repository has several, ask which one the skill fills. A template that already
exists is the repository's; leave it.

`reviewSkill` is `review` where the kit's `review` is installed beside this skill, and its Configure
sets up the reviewers. An old `review` block here belongs to that Configure: leave it for it to
move. With `null`, Step 5 reports the PR as unreviewed.

Every repository gets the watch rules that the built-in `/ship`, `/steward` and hosted PR Steward
read. The file points at this config, so it needs no tailoring:

```bash
test -e .claude/skills/steward/SKILL.md ||
  { mkdir -p .claude/skills/steward && cp .claude/skills/pr/templates/steward.md .claude/skills/steward/SKILL.md; }
```

The sandbox write-protects `.claude/skills/`, so run it outside the sandbox. Tell the user that
hosted PR Steward reads the file from the default branch, so it applies there once merged, and that
anyone who can merge can rewrite the watch's instructions, so review changes to it as you would a CI
workflow change. A file that already exists is the repository's; leave it.

Show the user every file you wrote, then return to `SKILL.md` § Step 1.

## Porting

Never hardcode a repository path, command or convention in `SKILL.md`; it belongs in
`pr.config.json` or `pr.config.md`. To port, copy this directory without `pr.config.*` and run it;
`templates/` ships with it as the PR template and the watch rules.
