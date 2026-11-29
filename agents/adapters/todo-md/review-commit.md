# Description: todo-md reviewer local VCS commit authority (vcs_mode=commit) without remote push
- Reviewer local commit (`vcs_mode=commit`): After updating `TODO*.md` with the
  review outcome and running `{cmd:todo} --check`, commit any verified
  uncommitted working-tree deliverables (on a `Pass` review of a
  `vcs_mode=tree` task) together with `TODO.md` and `TODO_ARCHIVE.md` when they
  reside inside `Workdir`, without pushing to remote.
