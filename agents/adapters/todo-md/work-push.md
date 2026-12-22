# Description: todo-md work/law commit-and-push handoff (vcs_mode=push) with release tagging on DONE and post-push CI/release verification
- Commit and push handoff (`vcs_mode=push`): In the final guarded commit step
  (after the printed diff passes the pre-commit diff audit), close any active
  task via `{{cmd:todo}} --done <ID> -m "<summary>"` (adding `--archive` when
  `{{done_target:REVIEW}}` is `DONE`), commit the target deliverable or rule
  files (staging modified `TODO.md` / `TODO_ARCHIVE.md` files only when
  `TODO.md` resides inside `Workdir`), dynamically bump `VERSION`, rebuild any
  configured single-file artifacts, create the annotated release tag `vX.Y.Z`
  when `release` rules are active and the task transitions to `DONE`, and push
  to remote. After pushing commits or an annotated `vX.Y.Z` release tag, verify
  any configured post-push remote CI and release checks before concluding the
  session; if any remote check or release step fails, resolve in-scope failures
  in a pushed follow-up commit within active `role=work` or `role=law` authority
  (re-verifying remote checks without rewriting pushed commits or tags), record
  a blocking follow-up task via `{{cmd:todo}} --add` for any unresolved remote
  CI or release failure, and report any remote failure immediately.
