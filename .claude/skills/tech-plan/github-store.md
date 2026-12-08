# The `github` store

Read with `SKILL.md` when `store` is `github`. Each section here replaces or adds to the `repo`
behaviour of the `SKILL.md` section it names.

## § 1. Name it

This replaces the slug paragraph. A plan has no slug. Its issue gets a sentence title like the
repository's other issues, saying what the plan does: `Cap pr's CI fix attempts and hand back`.
Everything else cites the issue number.

## § 3. Render

Render `templates/tech-plan-issue.md.template` to a scratch file instead of copying the plan
template; it becomes the issue body. Join each `## Default steps` item onto one line, since a
formatter may wrap them in the config. Never run `format`: it rewraps prose, and GitHub renders each
newline in an issue body as a line break. Then run steps 1–4 and the placeholder check from
`SKILL.md` § 3 on the scratch file.

After the placeholder check, create the issue, put it on the Project, and set its `Status` (§ 4).
Write each `'` in the title as `'\''`, since the title sits in single quotes:

```bash
url=$(gh issue create --title '<title>' --body-file <scratch file>)
gh project item-add <project.number> --owner <project.owner> --url "$url"
gh project item-edit <project.number> --owner <project.owner> --url "$url" --field Status --value Todo
```

## § 4. Masthead

Leave `Status:` out. The Project's `Status` field holds it as `Todo`, `Parked`, `In Progress` or
`Done`, and this skill writes only the first two.

## § 6. Spinning an item out

The edit to the predecessor goes through § 9's issue-body edit.

## § 7. Links

Cite another plan as `#N`. A relative link in an issue resolves against the issue's URL, so link a
file by its blob URL on the base branch, or name it in backticks. The `repo` rules don't apply.

## § 8. Hand off

The issue is live once created; give the user its URL.

## § 9. Advancing a plan

The edits wait until the PR has a number. Tick the boxes the PR completes and add it to `PRs:` in
the issue body, then set `Status` to `In Progress` if it isn't. An issue body has no merge, and the
last write wins, so fetch it right before you write. `printf` drops the newline `--jq` adds, which
would otherwise pile up at the end of the body, one per edit:

```bash
printf '%s' "$(gh issue view <n> --json body --jq .body)" > <scratch file>
# edit the scratch file
gh issue edit <n> --body-file <scratch file>
gh project item-edit <project.number> --owner <project.owner> \
  --url "$(gh issue view <n> --json url --jq .url)" --field Status --value 'In Progress'
```

A PR that advances a plan without closing it links the issue as plain `#N`, which doesn't close it.
If the PR closes unmerged or drops a step, untick its boxes and take it out of `PRs:`.

## § 10. Closing a plan

Nothing moves, and there are no outbound relative links to fix. If completion only became clear
after the merge, close the issue by hand. Otherwise the PR body carries `Closes #N`. GitHub acts on
it only when the PR merges into the default branch, so in a stack it goes on the PR that does.
Merging closes the issue, and the Project's "Item closed" workflow sets `Status` to `Done`; if it
didn't, set it with § 9's `item-edit`.

For inbound links, grep for the issue's URL in place of the slug, and read the other issues and PRs
that cite it as `#N`:

```bash
gh api --paginate repos/{owner}/{repo}/issues/<n>/timeline \
  --jq '.[] | select(.event == "cross-referenced") | .source.issue.html_url'
```
