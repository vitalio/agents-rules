# Description: todo-md backlog governance for planning, design, review, and legislative sessions
- `todo` role-prefix routing & status readiness (`NEW` vs `NEXT`): Map task
  prefixes to roles (`F` for features and `B` for bugfixes under `role=work`,
  `D` for design tasks under `role=design`, and `L` for standalone rule or
  bundle tasks under `role=law`). Never ask the user to choose between `NEW`
  and `NEXT`: create or update tasks via `{cmd:todo} --add` and
  `{cmd:todo} --edit`, keeping unscoped ideas, drafts, or future milestone
  roots requiring `role=plan` as `NEW`, and setting or promoting
  (`{cmd:todo} --promote <ID>`) fully scoped, user-agreed tasks with concrete
  acceptance criteria and wired dependencies directly to `NEXT`.
- `plan`/`design`/`law` backlog closure: In `role=design` and `role=law`, close
  the active `D*` or `L*` task with `{cmd:todo} --done <ID>` in the final
  guarded commit step together with the agreed documentation or rule changes
  (staging `TODO.md` and `TODO_ARCHIVE.md` into the commit only when `TODO.md`
  resides inside `Workdir`, bumping `VERSION` and tagging `vX.Y.Z` when
  `release` rules apply, and pushing to remote on Git when a remote is
  configured). In `role=plan`, commit (and push on Git when a remote is
  configured) updated in-repo `TODO.md` / `TODO_ARCHIVE.md` files once the user
  agrees on the task breakdown.
