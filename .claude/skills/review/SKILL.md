---
name: review
description: >
  Review a pull request, or the current branch or worktree against its base, with reviewers that
  start from fresh context: the built-in `/code-review` in a subagent, Copilot on a PR where the
  repository uses it, and the adversarial and editorial reviewer agents where the changed paths call
  for them. Checks every finding against the code and reports it. Triggers: "review this branch",
  "review PR 42", "run the reviewers"; the `pr` skill runs it on the branch before pushing, and on
  the PR for the reviewers that need one.
allowed-tools: [Bash, Read, Agent, Skill]
---

# Review a change

Repository values live in `review.config.json` beside this file. If it's absent or missing a key,
read `CONFIGURE.md` beside this file and follow it first.

No reviewer gets your conclusions, the author's, or another reviewer's. Each one starts from the
target alone, because a reviewer handed reasoning hands it back. That's why `/code-review` runs in a
subagent rather than in this session.

## 1. Pin the target

- **A PR number:** `gh pr view <n> --json number,baseRefName,headRefOid,url`. The base is
  `baseRefName`, unless the caller named one. The adversarial reviewer builds what's checked out, so
  if `git rev-parse HEAD` isn't `headRefOid`, make a worktree at it under a scratch directory
  (`git fetch origin pull/<n>/head && git worktree add --detach <path> FETCH_HEAD`), run every step
  from there, and remove it after the report.
- **Nothing, a branch or a worktree path:** the checkout is that path, or this one. The base is the
  one the caller named, or `baseBranch`. If the branch has an open PR, `gh pr list --head <branch>`
  finds it: treat it as that PR, unless the caller asked for the local branch. Then review the
  checkout, and the reviewers that need a PR skip it.

Then collect the changed paths. Reviewers read commits, so uncommitted changes aren't reviewed: say
so if `git status --short` shows any. An empty list means there's nothing to review, so stop. Every
reviewer below decides from this list, judged by the paths, not the branch prefix:

```bash
git fetch origin <base> -q && git diff --name-only origin/<base>...HEAD
```

## 2. Pick the reviewers

Say which run and why each other one doesn't:

- **`/code-review`** runs at the `codeReview` level, unless it's `null` or every path matches
  `skipWhenOnly`.
- **Copilot** runs only on a PR, and only if `copilot` isn't `null` and some path falls outside
  `skipWhenOnly`. When every path matches, say Copilot and `/code-review` skipped it **by choice**.
- **`adversarialAgent`** runs when any path matches `adversarialWhenAny`.
- **`editorialAgent`** runs when any path matches `editorialWhenAny`.

When the caller says it already reviewed this branch before its PR existed, only the reviewers that
need a PR run: say the others ran on the branch.

## 3. Run them in the same window

Start every reviewer in one message, so they run at once.

- **`/code-review`:** spawn a `general-purpose` subagent with only this brief:

  > Invoke the `code-review` skill with the Skill tool, with args `<codeReview> <target>`, in the
  > repository at `<checkout path>`. `<target>` is the PR number, or the branch name, whose base is
  > `<base>`. Don't review the code yourself, and don't edit, commit or push anything. Report every
  > finding verbatim: file, line, summary, failure scenario and severity. If the Skill tool or the
  > skill fails, quote the error.

  If the subagent can't invoke the skill, run `/code-review` in this session instead, and say in the
  report that its findings didn't come from a fresh context.

- **Copilot:** read `copilot.md` beside this file to request it, wait for it and read what it finds.
- **Adversarial reviewer:** give it the checkout path, `origin/<base>`, the PR number if there is
  one, and where a defect would hurt. Never `/code-review`'s or Copilot's findings.
- **Editorial reviewer:** give it the checkout path, `origin/<base>`, and the PR number if there is
  one.

## 4. Check the findings

Verify every finding against the code before reporting it, against `origin/<base>` when the branch
is behind. Read each Copilot review's body as well as its inline comments; `copilot.md` says where
it hides findings. Merge findings that name the same defect, and keep every reviewer that raised it.

Give each finding one check:

- **holds:** with the command output or the lines that show it;
- **doesn't hold:** with the output that disproves it;
- **can't tell:** with what would settle it.

## 5. Report

One entry per finding, most harmful first: `path:line`, the defect in one sentence, the reviewers
that raised it, its check and evidence, and whether it's a defect or taste. A Copilot finding also
gives its comment id, or says it was suppressed, so the caller can reply on its thread. Then name
each reviewer that ran, each that was skipped and why, and whether `/code-review` ran in a subagent
or here.

When the user ran it, stop there: they pick which findings to address. When a skill such as `pr`
called this one, hand the report back to it; it answers the findings. Never comment on, approve or
push to the PR from here.
