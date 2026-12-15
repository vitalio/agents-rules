# 🎯 [NEXT] L32: Require committing and pushing modified child-repository backlog files and auditing workspace status in orchestrator sessions

- Bump: `PATCH`
- Update `agents/collab/multi-repo.md` (included by `agents/orchestrator.bundle`) and `agents/adapters/todo-md/backlog.md` so orchestrator sessions never leave uncommitted or unpushed backlog changes in child repositories:
  - **`agents/collab/multi-repo.md`**:
    - Require that whenever an orchestrator session records or updates tasks in child repository backlogs (`TODO.md` / `TODO_ARCHIVE.md`), it must commit (and push when a remote is configured) those backlog file changes in each modified child repository before committing the orchestrator repository's own backlog, and verify clean work-tree status across all orchestrated repositories before ending the session.
  - **`agents/adapters/todo-md/backlog.md`**:
    - In `` `plan`/`design`/`law` backlog closure ``, expand `in-repo TODO.md / TODO_ARCHIVE.md updates` to cover committing and pushing both in-repo `TODO.md` / `TODO_ARCHIVE.md` updates and any child-repository `TODO.md` / `TODO_ARCHIVE.md` updates made during an orchestrator `plan` or `design` session.
