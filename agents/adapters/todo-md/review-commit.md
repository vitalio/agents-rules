# Description: todo-md reviewer local VCS commit authority (vcs_mode=commit) without remote push
- Reviewer local commit (`vcs_mode=commit`): After updating `TODO*.md` with the
  review outcome, commit in-repo `TODO.md` and `TODO_ARCHIVE.md` (when
  `TODO.md` resides inside `Workdir`) together with any verified uncommitted
  working-tree deliverables on a `Pass` review of a `vcs_mode=tree` task (never
  staging unverified working-tree deliverables on a `Fail` review or drift
  audit), without pushing to remote.
