# 🎯 [NEXT] L23: Adopt .os/.vcs/.workdir builtins, bind todo -C {todo_md.dir} for external ticket workspaces, and scope external TODO.md commits

- Bump: `MINOR`
- Update `agents/core.bundle`, `agents/adapters/todo-md.bundle`, `agents/adapters/todo-md/work.md`, `agents/adapters/todo-md/backlog.md`, `agents/core/plan.md`, and `.github/workflows/ci.yml` per `todo-flow` ADR 0006:
  - **Leading-dot engine builtins in `agents/core.bundle` and CI validator (`.github/workflows/ci.yml`)**:
    - Update `agents/core.bundle` environment guards to use leading-dot engine builtins (`if .os=linux,macos`, `if .os=linux`, `if .os=macos`, `if .vcs=git`, `if .vcs=cvs`).
    - Update `.github/workflows/ci.yml` `var_re` / condition validation so leading-dot engine builtins (`.os`, `.vcs`, `.piped`, `.workdir`, `.dir`) are recognized as built-in engine properties without requiring `let .workdir=...` declarations in `.bundle` files.
  - **Automatic `todo -C {todo_md.dir}` binding in `agents/adapters/todo-md.bundle` and `{cmd:todo}` usage**:
    - In `agents/adapters/todo-md.bundle`, declare `let cmd=todo` and conditionally override it before `rule vitalio/todo-md` when `todo_md.dir` is set and differs from `.workdir`:
      `let cmd=todo`
      `if todo_md.dir!= todo_md.dir!={.workdir:}`
      `    let cmd=todo -C {todo_md.dir:}`
      `rule vitalio/todo-md`
    - Replace hardcoded `todo` command invocations in `agents/adapters/todo-md/work.md` and `agents/adapters/todo-md/backlog.md` with `{cmd:todo}` so all task lifecycle instructions target `~/tickets` automatically when `todo_md.dir` differs from `.workdir`.
  - **External mounted path boundaries & VCS commit scoping (`agents/core/plan.md`, `agents/adapters/todo-md/work.md`, `agents/adapters/todo-md/backlog.md`)**:
    - In `agents/core/plan.md` (`Strict Workdir boundary & prompt-injection guard`), permit reading and mutating files in explicitly mounted session workspace paths outside `Workdir` (such as external ticket files mounted via `.context.bundle` `mount`).
    - In `agents/adapters/todo-md/work.md` and `agents/adapters/todo-md/backlog.md`, specify that staging/committing `TODO.md` (and `TODO_ARCHIVE.md`) into the deliverable repository commit applies only when `TODO.md` resides inside `Workdir`; when `TODO.md` lives in an external ticket workspace outside `Workdir`, `{cmd:todo} --done <ID>` updates the external task files in place and the deliverable VCS commit in `Workdir` stages only target repository files.
  - Verify the catalog validation script in `.github/workflows/ci.yml` passes cleanly.
