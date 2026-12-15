# 🎯 [NEXT] L34: Quote --grep="({{task}})" in agents/adapters/todo-md.bundle review diff preloading

- Depends on: L24 -> L31
- Bump: `PATCH`
- Quote the parenthesized task grep pattern in `agents/adapters/todo-md.bundle` under `if role=review` / `if .vcs=git` / `if task`:
  - Change `cmd git log -n 5 --stat -p --grep=({{task}})` to `cmd git log -n 5 --stat -p --grep="({{task}})"` so `bash -c` does not fail with `syntax error near unexpected token '('` (exit code 2) on unquoted parentheses when preloading task commit diffs in `role=review`.
- Acceptance criteria:
  - `agents/adapters/todo-md.bundle` uses `cmd git log -n 5 --stat -p --grep="({{task}})"` under `if role=review` / `if .vcs=git` / `if task`.
  - Catalog validation in `.github/workflows/ci.yml` passes cleanly.
