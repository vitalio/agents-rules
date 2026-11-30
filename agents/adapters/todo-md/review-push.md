# Description: todo-md reviewer commit, release tagging, and remote push authority (vcs_mode=push)
- Reviewer commit, release & push (`vcs_mode=push`): After updating `TODO*.md`
  with the review outcome, commit in-repo `TODO.md` and `TODO_ARCHIVE.md` (when
  `TODO.md` resides inside `Workdir`) together with any verified uncommitted
  working-tree deliverables on a `Pass` review of a `vcs_mode=tree` task (never
  staging unverified working-tree deliverables on a `Fail` review or drift
  audit). When a reviewed task passes and transitions to `✅ [DONE]` under
  active `release` rules, dynamically bump `VERSION`, rebuild any configured
  single-file artifacts, create the annotated `vX.Y.Z` release tag on the
  release commit, and push commits (and release tag) to remote.
