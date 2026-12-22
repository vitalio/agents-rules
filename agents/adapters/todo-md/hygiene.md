# Description: todo-md backlog readiness, handoff-orthogonal task scope, and hygiene rules across single-role and multi-role workflows
- Backlog readiness (`NEW` vs `NEXT`): Never ask the user to choose between
  `NEW` and `NEXT`. Create or update tasks via `{{cmd:todo}} --add` and
  `{{cmd:todo}} --edit`, keeping unscoped ideas, drafts, or multi-step roots
  as `NEW`, and setting or promoting (`{{cmd:todo}} --promote <ID>`) fully
  scoped, user-agreed tasks with concrete acceptance criteria and wired
  dependencies directly to `NEXT`.
- Task specification scope & handoff orthogonality: Keep task bodies and
  `Acceptance criteria` scoped to target deliverable or rule changes and local
  verification checks inside `Workdir` (allowing declarative release-bump
  metadata when `release` rules apply, or cross-repository milestone checks
  when multi-repository orchestration rules apply) — never embed imperative VCS
  commit, version-bump or release-tagging, remote-push, post-push CI/release
  verification, or `REVIEW`/`DONE` disposition steps governed by `done_target`,
  `vcs_mode`, and active `release` rules.
- Backlog hygiene & validation: Wire task prerequisites via `--depends` when
  ordering work, close obsolete or duplicate tasks via
  `{{cmd:todo}} --cancel <ID> -m "<reason>"`, and run `{{cmd:todo}} --check`
  after batch backlog updates to verify task structure and dependency links.
