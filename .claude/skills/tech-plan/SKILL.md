---
name: tech-plan
description: >
  Write a new tech plan, spin a deferred item out into its own plan, or archive a finished one, as a
  file in the repository or as a GitHub issue on a Project. Asks what the repo can't answer, then
  gets the name, masthead, links and cross-references right. The PR skill owns status, the step
  boxes and when to archive. Triggers: "write a tech plan", "plan this before we build", "spin that
  deferred item into its own plan", "capture that as a plan", entering plan mode on anything of
  three or more steps.
allowed-tools: [Bash, Read, Write, Edit, Grep, AskUserQuestion]
---

# Write, spin out or archive a tech plan

This skill owns the plan format: the layout, masthead and sections below, and the templates in
`templates/`. A repository supplies only its store, seeded steps and neighbours, beside this file:
`tech-plan.config.json` for machine-readable keys and `tech-plan.config.md` for prose, under fixed
headings. If either is absent or incomplete, read `CONFIGURE.md` beside this file and follow it
first. Otherwise read both, including the `## Gotchas` section, then start at § 0.

One plan per initiative. After creation, its status, step boxes and closing belong to `prSkill`, on
the PR that changes what's true. This skill writes no implementation.

**`store` says where plans live.** In `repo`, a plan is a file under `plans.active`, and its
masthead holds its status. In `github`, a plan is an issue in this repository, on the Project in
`project`, and the Project's `Status` field holds its status. A config with no `store` key is
`repo`. In `github`, also read `github-store.md` beside this file now: the sections below describe
`repo`, and it replaces or adds to each one it names.

## 0. Is this a plan?

The bar is three or more steps, or an architectural decision. Below it, route the work rather than
dropping it, or it gets folded into the current change:

| It is…                                            | Destination                                                                     |
| ------------------------------------------------- | ------------------------------------------------------------------------------- |
| Multi-step work, or work that needs sequencing    | a plan — this skill                                                             |
| A decision, where the decision is the deliverable | an ADR, in `destinations.adr`                                                   |
| One task this session's context has polluted      | a prompt written to a file, run in a fresh session                              |
| A fact rather than work                           | the doc that owns it, else `destinations.lessons` if it clears that place's bar |

A plan whose honest outcome is "don't build it" is an ADR. A plan may carry a decision and then do
the work; it cites the ADR for the why.

**Writing an ADR.** Start from the repository's own ADR template in `destinations.adr` if it has
one, otherwise from `templates/adr.md.template` beside this file, and number it after the highest
there. Its masthead holds only what never changes, the date and `Supersedes:`; status and deciders
live in git and the merging PR. A merged ADR is frozen: replacing one takes a new ADR with
`Supersedes:`, plus a `> **Superseded by ADR NNNN.**` line under the old one's title, and an
addition is edited into its section and logged under `## Amendments`.

**Refuse two things.** A second plan for an initiative that has one: extend it or spin out of it (§
6), and never suffix a name to dodge a collision. And "plan it and build it": write the plan and say
the build is a separate session, because the plan is the review gate.

```bash
# repo: the directory test settles the collision; archived slugs collide too.
test -d <plans.active>/<slug> -o -d <plans.archive>/<slug> && echo "EXISTS"
# github: closed issues collide too. Terms are ANDed, so search one key noun at a time.
gh issue list --state all --search '<key noun> in:title' --json number,title,state
# The grep only finds who mentions it. A plan needn't contain its own name.
grep -rln '<slug or key noun>' --include='*.md' .
```

## 1. Name it

In `repo`, a plan is `<plans.active>/<slug>/tech-plan.md`. The slug is kebab-case, two to five
words, a noun phrase for the initiative: `search-filters`, not `add-search-filters`. It's the grep
handle § 10 depends on, so if it's a substring of an existing slug, propose another and ask.

The active directory, or the Project's open items, is the open queue, not in-flight work. A plan is
also the cheap capture slot for a tangent, so unstarted plans there are expected.

## 2. Ask once, batched

Derive what the repo answers first: name collisions, whether a named blocker is `complete` (`Done`
on the board in `github`), what the last relevant PR did, which plan already owns the question, what
things are currently called. With `tickets` set, find the ticket the plan serves; with
`tickets.skill` set, read it through that skill. The ticket says what's wanted; the plan decides
how, so the ticket's text is input to the questions below, not answers to them.

Then ask the rest in one `AskUserQuestion` round, recommendation first, with "go with those" a valid
answer:

- **The problem and who feels it,** and what drives it, since that decides who has to agree.
- **The approach and the rejected alternative.** Without the rejection the decision gets
  re-proposed.
- **The success criterion,** written before the answer is known. It becomes `**Done means:**`. No
  criterion because the deliverable is a judgement means it's an ADR (§ 0).
- **What's out of scope.**
- **The owner.** Default `unassigned`; never write yourself or the requester in unbidden.

Ask where a claimed measurement would be checked, and for the output rather than a description.
**Never invent.** An unanswered field is `—` and gets named in `## Open questions`.

## 3. Render

In `github`, follow `github-store.md` § 3 instead. Otherwise the plan is the file:

```bash
mkdir -p <plans.active>/<slug>
cp .claude/skills/tech-plan/templates/tech-plan.md.template <plans.active>/<slug>/tech-plan.md
```

The `.template` suffix keeps formatters and linters off the source; the copy is a real document.
Then:

1. Delete the leading HTML comment. It's addressed to you.
2. Replace `{{DefaultSteps}}` with the items under `## Default steps`, or delete the line if there
   are none.
3. Delete every seeded section you have nothing for (§ 5), and `**Ticket:** {{Ticket}}` when
   `tickets` is `null`.
4. Substitute every other placeholder.

Run `format` on the file if it's set. Then check for leftover placeholders:

```bash
grep -nE '\{\{[A-Za-z][A-Za-z0-9-]*\}\}' <plan>
case $? in
  1) ;; # pass: grep read the file and found nothing
  0) echo "UNSUBSTITUTED PLACEHOLDERS ABOVE"; exit 1 ;;
  *) echo "grep could not read that file — check the path"; exit 1 ;;
esac
```

Only exit 1 passes. An `if` would read grep's exit 2 (unreadable file) as clean. A plan _about_
templates trips the gate on correct prose; read the hits rather than widening the pattern.

## 4. Masthead and body

The masthead is one bold run, not a list or front matter:

```
**Status:** not started **Owner:** unassigned **Started:** 2026-09-17 **PRs:** —
```

- `Status:` is `not started`, `parked` (deferred by decision), `in progress` or `complete`. Write
  only the first two. Waiting on a person is a `Depends on:` field, not a status.
- `Ticket:` is the ticket's key in `jira`, or `#N` in `github`. Other skills read it to find the
  ticket a branch works on.
- Unfilled is `—`, never `TBD` or omitted.
- Extra fields join the run: `Completed:`, `Depends on:`, `Blocks:`, `Predecessor:`. Past about five
  PRs, switch to a `| Field | Value |` table.
- Something true of the whole plan (an archive note, a scope change) goes in a `> **…**` blockquote
  under the masthead.

`## Problem` is two or three sentences. `## Approach` ends with `**Rejected:**` and why.
`## Constraints & decisions` holds settled scope, `**Done means:**`, and any public API impact.
Record how steps map to PRs only where that mapping is part of the approach.

**Date every claim** with its measurement date or PR number. Unmeasured and unsourced means it's an
open question, not a constraint.

**Steps** are unchecked `- [ ]` items, each provably done and one paragraph with bold lead-ins. A
second paragraph means two steps. For multi-week work, group steps under `### N — Name`; a group is
a phase, a natural PR-series boundary and a cold-pickup point.

Number steps freely inside the plan, but never cite one by number from outside it, including in a
commit or PR body. Annotate the masthead's `PRs:` instead: `#210 — steps 1, 4 · #224 — step 3`.

## 5. Sections earn their place

Delete a seeded section you can't fill, and delete one whose job another section has taken over. Two
lists tracking the same thing drift apart. Optional sections (`## Verification`, `## Not in scope`,
`## Sequencing`, `## Outcome`) are added when there's content, never seeded.

**Sketch contracts, not code.** A plan may show what crosses a package boundary: a new type or
signature, a file layout, a table of which package owns what. It never shows a function body. The
steps and constraints say what the code must do, and a body turns the plan review into a code review
of a copy that drifts once the real code lands.

`## Open questions` need a human answer and should end empty. When one is resolved, strike it
through with the answer (`~~**Q**~~ — **answered in #NNN: …**`) if someone could re-open it.
Otherwise delete it.

`## Deferred / follow-ups` is work deliberately cut. Prefer spinning an item out (§ 6) over keeping
this plan open for it.

## 6. Spinning an item out edits both ends

Read the source item in full. Write the successor as a normal plan with its lineage in the masthead
(`**Predecessor:**`, or `**Blocks:** nothing. Spun out of …`), and a `## Problem` that says why now.
Then edit the predecessor's item to name the successor, keeping its short reasoning. Both ends, or
neither.

## 7. Links

Count depth from the plan's own directory. Write a sibling plan through its tree
(`../../<archive>/<other>/tech-plan.md`), never a bare `../<other>/`: the active and archive trees
are the same depth, so the bare form silently resolves inside whichever one the file is in. Resolve
every link you wrote against the filesystem.

## 8. Hand off

Ship it with `prSkill`.

## 9. Advancing a plan

`prSkill` decides when; this section says where. In `github`, follow `github-store.md` § 9.
Otherwise the branch edits the plan file: the masthead's `Status:` and `PRs:`, and the step boxes.

## 10. Closing a plan

In `github`, follow `github-store.md` § 10 alongside this section. Otherwise the PR that closes the
last open step does it, or a docs-only PR if completion only became clear after the merge. It moves
the plan:

```bash
git mv <plans.active>/<slug> <plans.archive>/<slug>
```

Then:

- **Deferred work:** spin each live item out (§ 6), or say in the masthead where it went.
- **Outbound links:** rewrite any bare `../<sibling>/` to the explicit form (§ 7) and resolve them.
- **Inbound links and claims:** `grep -rn '<slug>' --include='*.md' .`. Fix the paths, then read
  each sentence. "Blocked on X" now points at finished work; repoint it to whatever owns that thing
  now, or drop it.
