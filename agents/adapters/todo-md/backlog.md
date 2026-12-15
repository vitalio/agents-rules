# Description: todo-md multi-role prefix routing and closure rules for planning, design, review, and legislative sessions
- `todo` role-prefix routing: Map task prefixes to roles (`F` for features and
  `B` for bugfixes under `role=work`, `D` for design tasks under
  `role=design`, and `L` for standalone rule or bundle tasks under
  `role=law`).
- `plan`/`design`/`law` backlog closure: In `role=law`, close the active `L*`
  task with `{{cmd:todo}} --done <ID>` in the final guarded commit step together
  with the agreed rule or documentation changes (staging `TODO.md` and
  `TODO_ARCHIVE.md` into the commit only when `TODO.md` resides inside
  `Workdir`, bumping `VERSION` and tagging `vX.Y.Z` when `release` rules apply,
  and pushing to remote on Git when a remote is configured). In `role=design`
  and `role=plan`, once the user agrees on the design or task breakdown, close
  any active `D*` task with `{{cmd:todo}} --done <ID>` and commit (and push on
  Git when a remote is configured) any agreed `docs/adr/`, `AGENTS.md`, in-repo
  `TODO.md` / `TODO_ARCHIVE.md` updates, and any child-repository `TODO.md` /
  `TODO_ARCHIVE.md` updates made during an orchestrator `plan` or `design`
  session without bumping `VERSION` or tagging a release.
