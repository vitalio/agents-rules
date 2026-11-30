# Description: todo-md worker local commit handoff (vcs_mode=commit) without version bump, tag, or push
- Local commit handoff (`vcs_mode=commit`): In the final guarded commit step
  (after the printed diff passes the three-gate audit), run
  `{{cmd:todo}} --done <ID> -m "<summary>"` (adding `--archive` when
  `{{done_target:REVIEW}}` is `DONE`) and record a local VCS commit
  (`<Summary> (<ID>)`, staging `TODO.md` and `TODO_ARCHIVE.md` only when
  `TODO.md` resides inside `Workdir`) without bumping `VERSION`, creating a
  release tag, or pushing to remote.
