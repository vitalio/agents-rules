# Description: todo-md work/law commit-and-push handoff (vcs_mode=push) with release tagging on DONE
- Commit and push handoff (`vcs_mode=push`): In the final guarded commit step
  (after the printed diff passes the pre-commit diff audit), close any active
  task via `{{cmd:todo}} --done <ID> -m "<summary>"` (adding `--archive` when
  `{{done_target:REVIEW}}` is `DONE`) and commit the target deliverable or rule
  files (staging modified `TODO.md` / `TODO_ARCHIVE.md` files only when
  `TODO.md` resides inside `Workdir`). When `release` rules are active and the
  task transitions to `DONE`, include the dynamic `VERSION` bump and any
  configured single-file artifact rebuild in that release commit and create the
  annotated `vX.Y.Z` release tag on it. Push commits (and any `vX.Y.Z` release
  tag) to remote.
