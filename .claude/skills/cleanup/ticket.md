# Move the ticket

Read from `SKILL.md` when `ticketSkill` is set.

Read the ticket from the body of the request `SKILL.md` step 1 found, where the PR skill puts it,
through that skill's `keys`; if the body names none, find it as `ticketSkill`'s section on finding
the session's ticket says. Then propose, as one listed set per that skill's section on writes:

- **The transition, only when this merge finishes the ticket's work.** With more to merge, such as
  the rest of a stack or a plan's later steps, leave the status. Otherwise move it to its `qa`
  status, the default after a merge. Use `done` instead only when the merged change leaves nothing a
  tester could exercise, such as docs, tooling or a refactor with no change in behaviour, or when
  `qa` is `null`. A change to the UI is almost always testable.
- **A comment, only when what merged differs from what the ticket expects:** acceptance criteria
  left open, scope cut or deferred and where it went, or a decision that changes the ticket. Never a
  note that the PR merged.
