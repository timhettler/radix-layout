# Repository settings

These live in GitHub, not the tree: a clone doesn't carry them and grep can't
find them. Read the live values with `gh api repos/timhettler/radix-layout`
before trusting this page, and apply a row with its command. Most need admin
rights.

## Merging

| Setting                                    | Wanted     | Why                                                      |
| ------------------------------------------ | ---------- | -------------------------------------------------------- |
| `allow_squash_merge`                       | `true`     | One PR is one commit on `main`                           |
| `allow_merge_commit`, `allow_rebase_merge` | `false`    | Uniform history, so ancestry never reads as "merged"     |
| `squash_merge_commit_title`                | `PR_TITLE` | The PR title, a Conventional Commit, becomes the subject |
| `squash_merge_commit_message`              | `PR_BODY`  | The commit body is the PR's short description            |
| `delete_branch_on_merge`                   | `true`     | Branches don't outlive their PR                          |

```bash
gh api -X PATCH repos/timhettler/radix-layout -F allow_squash_merge=true -F allow_merge_commit=false \
  -F allow_rebase_merge=false -f squash_merge_commit_title=PR_TITLE \
  -f squash_merge_commit_message=PR_BODY -F delete_branch_on_merge=true
```

## Protecting `main`

Optional when one person works here. To require a PR and a passing `Verify`, and
block force-pushes and deletion:

```bash
gh api -X PUT repos/timhettler/radix-layout/branches/main/protection --input - <<'JSON'
{
  "required_status_checks": { "strict": false, "contexts": ["Verify"] },
  "enforce_admins": false,
  "required_pull_request_reviews": { "required_approving_review_count": 0 },
  "restrictions": null,
  "allow_force_pushes": false,
  "allow_deletions": false
}
JSON
```

Read the rules rather than the `protected` flag, which any ruleset sets:
`gh api repos/timhettler/radix-layout/branches/main/protection`, and
`gh api repos/timhettler/radix-layout/rulesets`. Some plans offer no protection
on a private repository; the first command then fails with a 403.

## Secrets

The workflows read these. GitHub never shows a secret's value, so a clone can't
carry one, nor can it be copied from another repository. Set each the repository
lacks, counting secrets its organization shares with it and its environments',
with `gh secret set <name> --repo timhettler/radix-layout`.

- `TURBO_TOKEN`: read by `ci.yml`.
- `TURBO_TEAM`: read by `ci.yml`.
- `RELEASE_TOKEN`: a fine-grained token on timhettler/radix-layout with
  Contents, Pull requests and Workflows read and write. `release.yml` opens the
  version PR with it, so CI runs on that PR.
- `NPM_TOKEN`: an npm granular token with read and write on every package in
  `@timhettler`, since one limited to selected packages can't publish a new one,
  and with two-factor bypass on, since CI can't enter a one-time password.

## Labels

The labeler can't create a label, so a missing one fails its run. These need
write access, not admin. Create only those `gh label list` lacks, since
`--force` would overwrite one's colour and description. `gh label list` shows 30
by default, so pass `--limit 100` before calling one absent.

```bash
gh label create 'feature' --repo timhettler/radix-layout --color 1d76db --description 'A feat/ branch'
gh label create 'bug' --repo timhettler/radix-layout --color d73a4a --description 'A fix/ branch'
gh label create 'documentation' --repo timhettler/radix-layout --color 0075ca --description 'A docs/ branch'
gh label create 'chore' --repo timhettler/radix-layout --color cfd3d7 --description 'Nothing a user of the project sees'
gh label create 'ci' --repo timhettler/radix-layout --color 5319e7 --description 'Repository automation'
gh label create 'dependencies' --repo timhettler/radix-layout --color 0366d6 --description 'Changes the lockfile'
gh label create 'agentic-workflows' --repo timhettler/radix-layout --color c5def5 --description 'Agent skills and instructions'
gh label create '@timhettler/config' --repo timhettler/radix-layout --color fbca04 --description 'Changes config/'
gh label create '@timhettler/radix-layout' --repo timhettler/radix-layout --color fbca04 --description 'Changes lib/'
gh label create '@timhettler/radix-layout-docs' --repo timhettler/radix-layout --color fbca04 --description 'Changes docs/'
```
