# Description: todo-md lifecycle integration for role=work (WIP activation, atomic --done to REVIEW on commit, and out-of-scope --add)
- `todo` worker lifecycle: Start the active task with `todo --status <ID> WIP`
  in the first execution step when it is not already `WIP`. Run
  `todo --done <ID>` only inside the final guarded commit step (after the
  printed diff has been audited and verified clean) to transition the code task
  from `🔵 [WIP]` to `🔎 [REVIEW]` for `role=review` verification, committing
  `TODO.md` atomically with the deliverable.
- Out-of-scope backlog items: Record out-of-scope findings via
  `todo --add <PREFIX> "<title>" -b "<problem and impact>"` (as `NEW` without
  `--depends`), and stage `TODO.md` into the final commit (or commit and push
  `TODO.md` immediately if no deliverable commit follows).
