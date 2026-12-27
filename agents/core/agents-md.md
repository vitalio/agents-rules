# Description: AGENTS.md authoring criteria (allowed and forbidden content, refactor test) for roles that write it
- `AGENTS.md` authoring criteria: Keep `AGENTS.md` the project-specific delta
  only, checked against:
  - Allowed content: product and architectural philosophy, cross-file
    invariants, negative constraints, component boundaries, and verification
    commands, stated as the project-specific delta only.
  - Forbidden content: names of source files, modules, functions, classes, or
    private helpers; per-module responsibilities; algorithm or protocol
    walk-throughs; copies of `README.md` or `--help` content; restatements of
    rules the session already loads from bundles. Move such detail to code
    docstrings, `README.md`, or `docs/adr/`.
  - Refactor test: keep an invariant only if it stays true after any internal
    refactor that preserves behavior; otherwise rewrite or drop it.
