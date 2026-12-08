# Stacked PRs

Read from `SKILL.md` when the branch is stacked on a parent PR.

A stacked PR's body names its parent where the template puts notes for the reviewer. If
`gh stack --version` succeeds (the [`github/gh-stack`](https://github.com/github/gh-stack)
extension), link the PR into the parent's stack after creating it. Name every PR in the stack,
bottom first, since it refuses a list that leaves one out:

```
gh stack link <each PR from the bottom of the stack to the parent> <n>
```

If that succeeds, the body tells the reviewer to merge with `gh stack merge <n> --squash --yes`,
which merges the parent with it, each as its own squash commit; add that with
`gh pr edit <n> --body-file <path>`. If the parent merges on its own, `gh stack checkout <n>`,
`gh stack rebase`, then `gh stack push`.

Without `gh stack`, the body says to merge the parent first. GitHub retargets this PR to the
parent's base only when the parent's branch is deleted. If the parent squash-merges, this branch
still carries the parent's original commits: rebase it with
`git rebase --onto origin/<parent's base> <parent's old tip>` and push with `--force-with-lease`
before it merges.
