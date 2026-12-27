# Description: todo-md work/law local commit handoff (vcs_mode=commit) without version bump, tag, or push
- Local commit handoff (`vcs_mode=commit`): In the final guarded commit step
  (after the printed diff passes the pre-commit diff audit and any loaded
  crystallization audit has printed a zero-findings pass on it), close any
  active task not returned to a blocked state or to the planner via
  `{{cmd:todo}} --done <ID> -m "<summary>"` (adding `--archive` when
  `{{done_target:REVIEW}}` is `DONE`) and record a local VCS commit of the
  target deliverable or rule files (`<Summary> (<ID>)` when closing `<ID>`,
  staging modified `TODO.md` / `TODO_ARCHIVE.md` files only when `TODO.md`
  resides inside `Workdir`) without bumping `VERSION`, creating a release tag,
  or pushing to remote.
