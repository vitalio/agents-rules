# Description: todo-md backlog governance for planning, design, review, and legislative sessions
- `todo` role-prefix routing & status readiness (`NEW` vs `NEXT`): Map task
  prefixes to roles (`F` for features and `B` for bugfixes under `role=work`,
  `D` for design tasks under `role=design`, and `L` for standalone rule or
  bundle tasks under `role=law`). Never ask the user to choose between `NEW`
  and `NEXT`: create or update tasks via `todo --add <PREFIX> "<title>" ...`
  and `todo --edit <ID> ...`, keeping unscoped ideas, drafts, or future
  milestone roots requiring `role=plan` as `NEW`, and setting or promoting
  (`todo --promote <ID>`) fully scoped, user-agreed tasks with concrete
  acceptance criteria and wired dependencies directly to `NEXT`.
- Role-specific backlog closure & `WIP -> REVIEW -> DONE` handoff: Run
  `todo --check` before committing backlog updates. In `role=design` and
  `role=law`, close the active `D*` or `L*` task with `todo --done <ID>` in the
  final guarded commit step together with the agreed documentation or rule
  changes. In `role=review`, verify `🔎 [REVIEW]` code tasks handed off by
  `role=work` (via `todo --done <ID>`): once agreed with the user, run
  `todo --done <ID>` or `todo --done REVIEW` to archive verified tasks as
  `✅ [DONE]`, or run `todo --promote <ID>` + `todo --append <ID>` when
  returning findings to `🎯 [NEXT]`. In `role=plan` and `role=review`, commit
  and push the updated `TODO.md` / `TODO_ARCHIVE.md` files once the user agrees
  on the task breakdown, review closure, or remediation items.
