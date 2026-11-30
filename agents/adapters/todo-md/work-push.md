# Description: todo-md worker commit-and-push handoff (vcs_mode=push) with release tagging on DONE
- Commit and push handoff (`vcs_mode=push`): In the final guarded commit step
  (after the printed diff passes the three-gate audit), run
  `{{cmd:todo}} --done <ID> -m "<summary>"` (adding `--archive` when
  `{{done_target:REVIEW}}` is `DONE`), commit the target deliverable files
  (staging `TODO.md` and `TODO_ARCHIVE.md` only when `TODO.md` resides inside
  `Workdir`), dynamically bump `VERSION`, rebuild any configured single-file
  artifacts, and create the annotated release tag `vX.Y.Z` when `release`
  rules are active and the task transitions to `DONE`, and push to remote.
