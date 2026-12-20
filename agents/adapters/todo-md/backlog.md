# Description: todo-md multi-role prefix routing and plan/design closure rules for planning, design, review, and legislative sessions
- `todo` role-prefix routing: Map task prefixes to roles (`F` for features and
  `B` for bugfixes under `role=work`, `D` for design tasks under
  `role=design`, and `L` for standalone rule or bundle tasks under
  `role=law`).
- `plan`/`design` backlog closure: In `role=design` and `role=plan`, once the
  user agrees on the design or task breakdown, close any active `D*` task with
  `{{cmd:todo}} --done <ID>` and commit (and push on Git when a remote is
  configured) any agreed `docs/adr/`, `AGENTS.md`, in-repo `TODO.md` /
  `TODO_ARCHIVE.md` updates, and any child-repository `TODO.md` /
  `TODO_ARCHIVE.md` updates made during an orchestrator `plan` or `design`
  session without bumping `VERSION` or tagging a release.
