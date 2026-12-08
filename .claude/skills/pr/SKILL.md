---
name: pr
description: >
  Use this skill when the user asks to create a pull request, open a PR, or ship the current branch
  on GitHub. Handles commit + push + `gh pr create` end-to-end using the repository's commit
  convention and PR template, lands the docs the branch owes, runs CI's checks and the review skill
  locally and answers what its reviewers report, so a single push carries the reviewed branch, then
  confirms CI. Use it over the built-in `/ship`, which doesn't read this skill's config.
allowed-tools: [Bash, Read, Edit, Agent, Skill]
---

# Create a Pull Request

Repository values live beside this file: `pr.config.json` for machine-readable keys and
`pr.config.md` for prose, under fixed headings. If either is absent or incomplete, read
`CONFIGURE.md` beside this file and follow it first. Otherwise read both, including the `## Gotchas`
section, then start at Step 1. Chain `activate &&` before every project command if it's set.

Before committing, run each `## Preflight` command whose condition the diff meets. Don't run what a
hook already runs: read the hook files `## Git hooks` points to.

Everything up to Step 7 is local, so the branch reaches GitHub checked, reviewed and documented in
one push, since each push can need the user's approval.

## Step 1 — Inspect branch state

In parallel: `git remote -v`, `git status`, `git branch --show-current`, `git diff`,
`git diff --staged`, `git log --oneline origin/<baseBranch>..HEAD`. Stop if the remote isn't GitHub.

Stop and ask if the branch is `baseBranch`, if untracked files look unrelated (env files, build
artifacts, anything outside the diff), or if the lockfile changed without a dependency change. That
last one is stale churn from another branch: check the lockfile out and reinstall.

**Is the branch stacked on another open PR?** It is when that PR's head is in this branch's history
and not yet in `baseBranch`. A shallow clone answers `--is-ancestor` wrongly, so if
`git rev-parse --is-shallow-repository` prints `true`, run `git fetch --unshallow origin` first:

```bash
git fetch origin -q
me=$(git branch --show-current)
gh pr list --state open --json number,headRefName --jq '.[] | "\(.number) \(.headRefName)"' |
  while read -r n ref; do
    [ "$ref" = "$me" ] && continue
    git merge-base --is-ancestor "origin/$ref" HEAD 2>/dev/null &&
      ! git merge-base --is-ancestor "origin/$ref" "origin/<baseBranch>" && echo "#$n $ref"
  done
```

If one prints, it's the parent; if several print, the parent is the one the others are ancestors of.
Stack on it rather than targeting `baseBranch`, so the PR's diff holds only this branch's commits.
From here on, `<base>` is the parent's branch for a stacked PR and `baseBranch` otherwise.

## Step 2 — Parse the branch name for commit type

Follow `## Commit convention`. Where the branch prefix names a type, it's a hint; the diff decides.
A labeler may read the prefix, so when the diff decides another type, rename the branch to match
(`git branch -m <type>/<rest>`) while origin doesn't have it yet. Once it's pushed, ask the user
first: a PR stays on the old name unless GitHub renames the branch.

## Step 3 — Stage and commit

**Docs this branch owes.** Only this step and Step 6 ask the doc questions. Answer each against the
diff:

- **Does a plan advance?** Update its status and step boxes, per `planSkill`'s section on advancing
  a plan. If `planSkill`'s `store` is `github`, those edits wait for Step 8, once the PR has a
  number.
- **Which ticket does this branch serve?** Only when `planSkill`'s config has `tickets`. With a
  `tickets.skill`, find it as that skill's section on finding the session's ticket says; in
  `github`, from the plan's `Ticket:` or what the user said. None found means ask, not guess.
- **Does this branch close the plan's last open step?** Close it per `planSkill`'s section on
  closing a plan: in `repo`, the archive move goes in this commit; in `github`, the Step 8 body
  carries `Closes #N`.
- Each question under `## Doc obligations`.
- **Did a correction reveal a mistake that could recur?** Prevent it with a check, or fix the doc
  that owns the topic. Add it to `lessons` only when neither can hold it.
- **Does any other doc restate what changed?** Grep the vocabulary of the fact you made false. This
  catches what the list above can't.

**Commit.** Stage files by name, never `git add -A`, and skip anything sensitive. Add a body only
when the why isn't obvious.

```
git commit -m "$(cat <<'EOF'
<subject>

<optional why>

Co-Authored-By: Claude <your current model name> <noreply@anthropic.com>
EOF
)"
```

Never `--no-verify`. If a hook fails, fix the cause and make a **new** commit; a failed hook created
no commit to amend. Don't reword a message to dodge the check or unstage the offending file. If a
commit was suspiciously fast, the hooks may not be installed; `worktreeSkill` has the check.

## Step 4 — Run CI's checks locally

Read the workflows `## CI` points at and run every check they run on a pull request, in their order,
over the whole tree. A hook that checked only the staged files doesn't stand in for one. Run them
all even after one fails, as a check that stops at the first failure hides the rest.

Fix each failure's cause, commit it as in Step 3, and run the checks again until all pass. Never
weaken a check to pass it; `checkBar` is the bar for changing one. Where `## CI` says a check needs
what this machine lacks, such as a service, a secret or another OS, say so: CI in Step 9 is its only
run.

## Step 5 — Review the branch and answer the findings

Run `reviewSkill` on this branch with `<base>`, telling it to review the local branch even if a PR
exists, so unpushed commits are what it reviews. The PR doesn't exist yet, so reviewers that need
one, such as Copilot, wait for Step 9. `reviewSkill` picks the reviewers, runs them and hands back
each finding checked against the code. With `reviewSkill` set to `null`, say the PR is
**unreviewed** and go to Step 6.

Act on each finding by the check `reviewSkill` gave it:

- **Agree:** fix it on this branch. If the fix widens scope or is a design call, ask.
- **Disagree:** keep the command output that disproves it for the hand-back.
- **Both:** fix the real defect your way and note why you didn't take the suggestion.

Commit the fixes as in Step 3, then run Step 4 again. Don't run `reviewSkill` again on the branch.

## Step 6 — Second docs pass

If the review changed code, re-ask Step 3's doc questions against what the branch does now. Then ask
what this branch taught that the next session would otherwise rediscover:

- a check that failed for a reason the diff didn't show, or passed while proving nothing
- a finding that names a repeatable mistake
- a command or API that fails open or means something other than its name
- something you got wrong and corrected

Prevent each with a check or a fix to the doc that owns it, and add to `lessons` only what neither
can hold. Commit as in Step 3 and run Step 4 again if anything changed. If there's nothing, say
"nothing durable this time".

## Step 7 — Push

**Is PR Steward on the PR?** Before every push to a branch that already has a PR, including the
pushes in Step 9, check for both kinds of Steward:

```bash
gh pr view <n> --json labels,comments \
  --jq '[.labels[].name], ([.comments[] | select(.body | startswith("<!-- claude-code-ship-local"))] | length)'
```

- **Hosted.** A `claude-pr-steward-watching` or `claude-pr-steward-is-working` label means it pushes
  there too, so stop and ask whether to leave the PR to it, make only this change, or take it over.
  It stands down when a person removes `claude-pr-steward-watching`, so the user removes it, not
  you.
- **Local.** `/steward` in a session labels nothing, but its comments open with
  `<!-- claude-code-ship-local -->`. A non-zero count means one may still be watching, so ask before
  pushing; `/steward stop` in its session ends it.

`git push -u origin <branch>`. After a local rebase use `--force-with-lease`, never `--force`, and
ask first if the branch has shared history. From a detached worktree, push to a fully-qualified ref;
`worktreeSkill` has the form. If a push hook fails, fix the cause and push again, as in Step 3;
never `--no-verify`.

## Step 8 — Create the PR

Read `template` first. Its comments are the rules for the title and each section.

```
gh pr create --base <base> --assignee @me --title "<title>" --body-file <path>
```

For a stacked PR, read `stacked.md` beside this file: the body names the parent, and the PR joins
the parent's stack.

Write the body to a scratch file with the template's sections, filled in and with its comments
removed.

Once the PR exists, update the issue of any plan kept in GitHub that Step 3 found this branch
advances, per `planSkill`.

**The ticket Step 3 found** goes in the body where the template puts links, ahead of the plan, since
`cleanup` reads it from the merged PR. In `github`, write `Closes #N` when this PR finishes the
ticket and leaves nothing for anyone to test, and `Refs #N` otherwise. GitHub closes the issue only
when the PR merges into the default branch, so in a stack `Closes` goes on the PR that does. With a
`tickets.skill`, write the ticket's URL. Once the PR exists, if the ticket hasn't reached that
skill's `review` status or one after it, propose moving it there, per its section on writes, and
move it on a yes. Never comment on the ticket from here; `cleanup` comments after the merge if what
merged differs from what the ticket expects.

## Step 9 — Confirm CI and the PR-only reviewers

`## CI` points at the workflows. In the same message, start the CI wait and run `reviewSkill` on the
PR number with `<base>`, telling it the branch was already reviewed, when Step 5 left a reviewer
that needs a PR, such as Copilot.

```
gh pr checks <n> --watch --fail-fast
```

⚠️ **An instant green is the previous head's.** Real runs take a minute or more. Before trusting
one, confirm `headRefOid` matches `git rev-parse HEAD` and the run ids are new:

```
gh pr view <n> --json headRefOid,statusCheckRollup \
  --jq '.headRefOid, (.statusCheckRollup[] | "\(.name // .context) \(.conclusion // .state) \(.detailsUrl)")'
```

Step 4 already passed, so a failure here is a difference between this machine and CI. Read it with
`gh run view <run-id> --log-failed`, check the fixes under `## CI`, fix the cause, and record the
difference as Step 6 does. Never weaken a check to pass it, here least of all. Don't hand back while
a check is red or running. If a run sits queued for minutes, say so with the URL. If a stacked PR
gets no run at all, the workflow probably filters `pull_request` by base branch; say so rather than
calling it green.

Answer a PR-only reviewer's findings as Step 5 does. To disagree with one that has a comment id,
reply on its thread with the output that disproves it:
`gh api -X POST repos/{owner}/{repo}/pulls/<n>/comments/<id>/replies -f body='…'`; the PR number is
required. For a suppressed finding, post a PR comment.

Put every fix from this step, CI's and the reviewers', in **one** push, after running Step 4 and
Step 6 again on what changed, then confirm CI again. After substantive fixes, re-request Copilot as
`copilot.md` beside `reviewSkill` says.

Hand back the PR URL, the check status, whether a review ran and what it raised, what you did with
each finding, with your reason for each you didn't take, and the ticket's move.
