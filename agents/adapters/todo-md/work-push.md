# Description: todo-md work/law commit-and-push handoff (vcs_mode=push) with mandatory release tagging on DONE
- Commit and push handoff (`vcs_mode=push`): In the final guarded commit step
  (after the printed diff passes the pre-commit diff audit and any loaded
  crystallization audit has printed a zero-findings pass on it), close any
  active task not returned to a blocked state or to the planner via
  `{{cmd:todo}} --done <ID> -m "<summary>"` (adding `--archive` when
  `{{done_target:REVIEW}}` is `DONE`) and commit the target deliverable or rule
  files (staging modified `TODO.md` / `TODO_ARCHIVE.md` files only when
  `TODO.md` resides inside `Workdir`). When `release` rules are active and the
  status after the `{{cmd:todo}} --done` call is `DONE`, the release is
  mandatory for shipped changes (per the mandatory release on pass rule):
  include the dynamic `VERSION` bump and any configured single-file artifact
  rebuild in that release commit and create the annotated `vX.Y.Z` release tag
  on it. When the status is `REVIEW`, cut no release (the reviewer releases on
  pass). Push commits (and any `vX.Y.Z` release tag) to remote. When no
  release is cut, state the reason (such as "release deferred to review") in
  the task note and the final summary.
