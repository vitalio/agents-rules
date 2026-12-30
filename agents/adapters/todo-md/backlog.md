# Description: todo-md multi-role prefix routing and plan/design closure rules for planning, design, review, and legislative sessions
- `todo` role-prefix routing: Map task prefixes to roles (`F` for features and
  `B` for bugfixes under `role=work`, `D` for design tasks under
  `role=design`, and `L` for every rule, bundle, or `AGENTS.md` task, local
  or shipped, under `role=law`), splitting a change that mixes code and rules
  into `F -> L`.
- `plan`/`design` backlog closure: In `role=design` and `role=plan`, after the
  agreed design or task breakdown is recorded, close any active `D*` task with
  `{{cmd:todo}} --done <ID>` and commit (and push on Git when a remote is
  configured) any agreed `docs/adr/` and in-repo `TODO.md` / `TODO_ARCHIVE.md`
  updates without bumping `VERSION` or tagging a release.
