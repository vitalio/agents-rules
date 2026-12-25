# Description: todo-md reviewer commit, mandatory release tagging, and remote push (vcs_mode=push)
- Reviewer commit, release & push (`vcs_mode=push`): After updating `TODO*.md`
  with the review outcome, commit in-repo `TODO.md` and `TODO_ARCHIVE.md` (when
  `TODO.md` resides inside `Workdir`) together with any verified uncommitted
  working-tree deliverables on a `Pass` review of a `vcs_mode=tree` task (never
  staging unverified working-tree deliverables on a `Fail` review or drift
  audit). When a reviewed task passes and transitions to `✅ [DONE]` under
  active `release` rules, the release is mandatory for shipped changes (per
  the mandatory release on pass rule): include the dynamic `VERSION` bump and
  any configured single-file artifact rebuild in that release commit and
  create the annotated `vX.Y.Z` release tag on it. Push commits (and any
  `vX.Y.Z` release tag) to remote. When no release is cut, state the reason in
  the task note and the final summary.
