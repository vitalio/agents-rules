# 🎯 [NEXT] L33: Include vitalio/context-bundle:bundle directive reference rule in role=law and bootstrap.bundle

- Bump: `MINOR`
- Wire the exported `vitalio/context-bundle:bundle` directive-language reference rule into legislative (`role=law`) and repository-bootstrap sessions across `agents/core.bundle`, `agents/bootstrap/bootstrap.bundle`, `agents/role/law.md`, `AGENTS.md`, and `README.md`:
  - **`agents/core.bundle`**:
    - Load `rule vitalio/context-bundle:bundle` when `role=law` (inside an `if role=law` guard in the role-conditional Layer 2 section of `agents/core.bundle`) so every `role=law` session automatically receives the complete `.context.bundle` and `.bundle` directive syntax (`let <k>=$(<cmd>)`, `file $(<cmd>)`, `workdir`, `mount`, `header`, `if`/`elif`/`else`, `.var` builtins, and `--trust`) with zero token overhead in `work`, `review`, `plan`, or `design` sessions.
  - **`agents/bootstrap/bootstrap.bundle`**:
    - Load `rule vitalio/context-bundle:bundle` in `agents/bootstrap/bootstrap.bundle` so greenfield and existing-repository bootstrap sessions (`role=design` with `bootstrap`) have the full `.context.bundle` directive reference when scaffolding `.context.bundle`.
  - **`agents/role/law.md` & docs (`AGENTS.md`, `README.md`)**:
    - Keep `agents/role/law.md` focused on legislative rigor, core-first taxonomy, iterative crystallization audits, and project tailoring conventions without duplicating the directive-level grammar provided by `vitalio/context-bundle:bundle`.
    - Update `README.md` and `AGENTS.md` to reflect that `core.bundle` (`if role=law`) and `bootstrap.bundle` include `vitalio/context-bundle:bundle`.
- Acceptance criteria:
  - `agents/core.bundle` includes `rule vitalio/context-bundle:bundle` under `if role=law`, and `agents/bootstrap/bootstrap.bundle` includes `rule vitalio/context-bundle:bundle`.
  - All `.md` and `.bundle` files under `agents/` and `AGENTS.md` pass the validation checks in `.github/workflows/ci.yml` (`<= 80` columns for rules, `# Description:` header on line 1, no decorative bold outside code, valid `.bundle` directives and conditions).

# 🎯 [NEXT] L32: Require committing and pushing modified child-repository backlog files and auditing workspace status in orchestrator sessions

- Bump: `PATCH`
- Update `agents/collab/multi-repo.md` (included by `agents/orchestrator.bundle`) and `agents/adapters/todo-md/backlog.md` so orchestrator sessions never leave uncommitted or unpushed backlog changes in child repositories:
  - **`agents/collab/multi-repo.md`**:
    - Require that whenever an orchestrator session records or updates tasks in child repository backlogs (`TODO.md` / `TODO_ARCHIVE.md`), it must commit (and push when a remote is configured) those backlog file changes in each modified child repository before committing the orchestrator repository's own backlog, and verify clean work-tree status across all orchestrated repositories before ending the session.
  - **`agents/adapters/todo-md/backlog.md`**:
    - In `` `plan`/`design`/`law` backlog closure ``, expand `in-repo TODO.md / TODO_ARCHIVE.md updates` to cover committing and pushing both in-repo `TODO.md` / `TODO_ARCHIVE.md` updates and any child-repository `TODO.md` / `TODO_ARCHIVE.md` updates made during an orchestrator `plan` or `design` session.
