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
- Backlog integrity & `plan`/`design`/`law` closure: Run `{cmd:todo} --check`
  before committing backlog updates. In `role=design` and `role=law`, close the
  active `D*` or `L*` task with `{cmd:todo} --done <ID>` in the final guarded
  commit step together with the agreed documentation or rule changes (staging
  `TODO.md` and `TODO_ARCHIVE.md` into the repository commit only when
  `TODO.md` resides inside `Workdir`; when `TODO.md` lives in an external
  ticket workspace outside `Workdir`, `{cmd:todo} --done <ID>` updates the
  external task files in place and the deliverable VCS commit in `Workdir`
  stages only target repository files). In `role=plan`, commit and push updated
  in-repo `TODO.md` / `TODO_ARCHIVE.md` files once the user agrees on the task
  breakdown.
