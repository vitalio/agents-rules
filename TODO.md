# 🎯 [NEXT] L31: Migrate agents/*.bundle if/elif conditions to canonical |, and/or, and unary key/!key syntax

- Bump: `PATCH`
- Migrate all `.bundle` files and documentation in `agents-rules` from legacy comma-separated `key=a,b`, space-separated implicit `AND`, and trailing `key=` / `key!=` conditions to canonical `|` value alternatives, explicit `and` / `or` operators, and unary `<key>` / `!<key>` predicates:
  - `agents/core.bundle`:
    - `if .os=linux,macos` -> `if .os=linux|macos`
    - `if role!=` -> `if role`
    - `if role=work,design,review code=1` -> `if role=work|design|review and code=1`
    - `if role=work,review code=1` -> `if role=work|review and code=1`
    - `if role=work,law` -> `if role=work|law`
  - `agents/adapters/todo-md.bundle`:
    - `if todo_md.dir!= todo_md.dir!={{.workdir}}` -> `if todo_md.dir and todo_md.dir!={{.workdir}}`
    - `if todo_md.role!=` -> `if todo_md.role`
    - `else if todo_md.status=WIP,NEXT` -> `else if todo_md.status=WIP|NEXT`
    - `else if todo_md.status=NEW,QUESTION,HOLD` -> `else if todo_md.status=NEW|QUESTION|HOLD`
    - `else if .piped=1` -> `else if .piped`
    - `if todo_md.task!=` -> `if todo_md.task`
    - `if todo_md.title!=` -> `if todo_md.title`
    - `if vcs_mode=` -> `if !vcs_mode` (in both `role=work` and `role=review` blocks)
    - `if role=plan,design,review,law` -> `if role=plan|design|review|law`
    - `if task!=` -> `if task`
  - `agents/adapters/todo-md-lite.bundle`:
    - `if todo_md.dir!= todo_md.dir!={{.workdir}}` -> `if todo_md.dir and todo_md.dir!={{.workdir}}`
    - `if todo_md.role!=` -> `if todo_md.role`
    - `if todo_md.task!=` -> `if todo_md.task`
    - `if todo_md.title!=` -> `if todo_md.title`
    - `if vcs_mode=` -> `if !vcs_mode`
    - `if role=plan,design,review,law` -> `if role=plan|design|review|law`
  - `agents/lang/python/python.bundle`:
    - `if role=work,review` -> `if role=work|review`
    - `if role=work,design,review stdlib_only=1` -> `if role=work|design|review and stdlib_only=1`
  - `agents/cli/cli.bundle`:
    - `if role=work,review` -> `if role=work|review`
    - `if role=work,design,review` -> `if role=work|design|review`
  - `agents/release/release.bundle`:
    - `if role=work,review single_file_build=1` -> `if role=work|review and single_file_build=1`
  - Sync `README.md` and `AGENTS.md` examples with the canonical `|`, `and`/`or`, and unary `<key>`/`!<key>` syntax, and verify all bundles with `context --list` and `context -b ...`.

# 🎯 [NEXT] L30: Clarify bootstrap rules for existing repositories, dynamic .context.bundle assembly, and AGENTS.md boundaries — *Follow-up from work-tunnel bootstrap review*

- Update agents/bootstrap/questionnaire.md and agents/bootstrap/scaffold.md to cover both greenfield repositories and initializing context-bundle in an existing repository.
- Explicitly require dynamic composition in .context.bundle (referencing vitalio/agents-rules bundles/rules) rather than running context --compile into AGENTS.md by default.
- Clarify that AGENTS.md (or local agents/*.md rules) must contain only concise project-specific rules and constraints, never compiled package dumps, and ask the user how to structure rules/bundles before scaffolding.
- Acceptance criteria: agents/bootstrap/ rules clearly distinguish dynamic .context.bundle assembly from --compile and define existing-repo initialization.
