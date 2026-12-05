# Description: todo-md backlog readiness, promotion, and hygiene rules across single-role and multi-role workflows
- Backlog readiness (`NEW` vs `NEXT`): Never ask the user to choose between
  `NEW` and `NEXT`. Create or update tasks via `{{cmd:todo}} --add` and
  `{{cmd:todo}} --edit`, keeping unscoped ideas, drafts, or multi-step roots
  as `NEW`, and setting or promoting (`{{cmd:todo}} --promote <ID>`) fully
  scoped, user-agreed tasks with concrete acceptance criteria and wired
  dependencies directly to `NEXT`.
- Backlog hygiene & validation: Wire task prerequisites via `--depends` when
  ordering work, close obsolete or duplicate tasks via
  `{{cmd:todo}} --cancel <ID> -m "<reason>"`, and run `{{cmd:todo}} --check`
  after batch backlog updates to verify task structure and dependency links.
