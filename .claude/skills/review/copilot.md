# Copilot review

Read from `SKILL.md` when `copilot` is set and the branch has earned a review.

## Request it

REST silently drops bot reviewers and returns 200. Use the mutation, and record the first command's
count as the poll's baseline:

```bash
pr_id=$(gh pr view <n> --json id --jq .id)
gh pr view <n> --json reviews \
  --jq '[.reviews[] | select(.author.login == "<copilot.login>")] | length'
gh api graphql -f pr="$pr_id" -f bot='<copilot.botId>' -f query='
  mutation($pr: ID!, $bot: ID!) {
    requestReviews(input: { pullRequestId: $pr, botIds: [$bot], union: true }) {
      pullRequest { reviewRequests(first: 20) { nodes { requestedReviewer { ... on Bot { login } } } } }
    }
  }' --jq '[.data.requestReviews.pullRequest.reviewRequests.nodes[].requestedReviewer.login]
           | map(select(. == "<copilot.login>"))'
```

A list holding the login means it worked; `[]` means it didn't, whatever the status code says. Don't
re-read `reviewRequests` later, because it empties once Copilot picks the request up. `reviews` is
what answers whether one happened. An empty answer means the requester has no Copilot licence or the
quota is spent. Neither is fixable by retrying, so report Copilot as **unreviewed** and carry on
with the other reviewers.

The reviewer's id is a `BOT_…` node. `copilot-swe-agent` in `suggestedActors` is the coding agent,
and `requestReviews` accepts it without complaint.

## Then wait for it

Run this as a **background** Bash call, since foreground `sleep` is blocked:

```
before=<the count you recorded>
found=""
for i in $(seq 1 11); do
  read -r count ts <<< "$(gh pr view <n> --json reviews \
    --jq '[.reviews[] | select(.author.login == "<copilot.login>")]
          | "\(length) \(last.submittedAt // "-")"')"
  [ "$count" -gt "$before" ] && { found=$ts; break; }
  [ "$i" -lt 11 ] && sleep 30
done
[ -n "$found" ] && echo "review at $found" || echo "no new review after 5 minutes"
```

It counts rather than checking existence, so a re-request waits for the new round. On a timeout, say
so and don't call the PR clean. A review can still arrive late.

## Reading its findings

Copilot hides most findings in a collapsed **Suppressed comments** block, often in a review with
nothing inline.

- `gh pr view <n> --json reviews` returns bodies, suppressed block included.
- `gh api repos/{owner}/{repo}/pulls/<n>/comments` returns inline comments and their ids.

The bot's login differs per surface (`Copilot` on inline comments), so match with
`select((.user.login // .author.login) | ascii_downcase | startswith("copilot"))`.

## Re-requesting

Re-request only after substantive fixes, not after replies or formatting. Set `before` to the
current round count and read the newest review, which can carry a `**Previously missed (N)**`
section. Check that its `submittedAt` is later than your last push.
