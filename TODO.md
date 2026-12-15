# 🎯 [NEXT] L35: Adopt bounded review diff preloading in adapters/todo-md and codify .gitattributes -diff for single-file builds

- Bump: `MINOR`
- Update `agents/adapters/todo-md.bundle`, `agents/release/single-file-build.md`, `.github/workflows/ci.yml`, and `README.md` to bound preloaded review diffs, suppress empty working-tree diff fragments, and codify `.gitattributes` `-diff` for generated single-file executables:
  - Configurable & bounded review diff preloading (`agents/adapters/todo-md.bundle`, `README.md`):
    - Declare `let review_diff=auto` (`auto | stat | full | none`) and `let review_max_tokens=16000` at the top of `agents/adapters/todo-md.bundle`.
    - Under `if role=review`:
      - When `if review_diff=full`, rebind `let review_max_tokens=0`.
      - When `if .vcs=git and review_diff!=none`: run `cmd(nonempty=1, max_tokens={{review_max_tokens}}) git diff --stat HEAD` if `review_diff=stat`, else `cmd(nonempty=1, max_tokens={{review_max_tokens}}) git diff HEAD`; and when `if task`: run `cmd(max_tokens={{review_max_tokens}}) git log -n 5 --stat --grep="({{task}})"` if `review_diff=stat`, else `cmd(max_tokens={{review_max_tokens}}) git log -n 5 --stat -p --grep="({{task}})"`.
      - When `if .vcs=cvs and review_diff!=none`: run `cmd(max_tokens={{review_max_tokens}}) cvs -nq update` and, when `if review_diff!=stat`, `cmd(max_tokens={{review_max_tokens}}) cvs diff -u`.
    - Document `review_diff` and `review_max_tokens` alongside `done_target`, `review_mode`, and `vcs_mode` in `README.md`.
  - Single-file build `.gitattributes` rule (`agents/release/single-file-build.md`):
    - Update `agents/release/single-file-build.md` (`<= 80` columns, no decorative `**`) to require marking the generated standalone executable with `<executable> -diff` in `.gitattributes` so `git diff` and `git log -p` do not duplicate modular `src/` patches inside the generated artifact.
  - CI `.bundle` directive validator (`.github/workflows/ci.yml`):
    - Update the `.bundle` validator in `.github/workflows/ci.yml` to accept `cmd(k=v, ...) <shell command>` alongside plain `cmd <shell command>` (validating non-empty `<shell command>` and `k=v` syntax inside `cmd(...)`, and tracking any `{{var}}` placeholders referenced across `.bundle` directives).
- Acceptance criteria:
  - `agents/adapters/todo-md.bundle` supports `review_diff` (`auto`, `stat`, `full`, `none`) and `review_max_tokens` (`16000` default, `0` under `full`), omitting empty `git diff HEAD` output via `nonempty=1`.
  - `agents/release/single-file-build.md` wraps within 80 columns and specifies `<executable> -diff` in `.gitattributes`.
  - The catalog validation script in `.github/workflows/ci.yml` passes cleanly across all rules, bundles, and `AGENTS.md`.
