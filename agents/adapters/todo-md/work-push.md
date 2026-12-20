# Description: todo-md work/law commit-and-push handoff (vcs_mode=push) with release tagging on DONE
- Commit and push handoff (`vcs_mode=push`): In the final guarded commit step
  (after the printed diff passes the pre-commit diff audit), close any active
  task via `{{cmd:todo}} --done <ID> -m "<summary>"` (adding `--archive` when
  `{{done_target:REVIEW}}` is `DONE`), commit the target deliverable or rule
  files (staging modified `TODO.md` / `TODO_ARCHIVE.md` files only when
  `TODO.md` resides inside `Workdir`), dynamically bump `VERSION`, rebuild any
  configured single-file artifacts, and create the annotated release tag
  `vX.Y.Z` when `release` rules are active and the task transitions to `DONE`,
  and push to remote.
