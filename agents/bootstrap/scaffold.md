# Description: Minimal repository scaffold (.context.bundle, AGENTS.md, task backlog) without overwriting, dynamic bundle assembly, and non-code orchestrator defaults
- Minimal scaffold: Once the user agrees the interview outcome, initialize
  version control when missing and create only the missing `.context.bundle`,
  `AGENTS.md`, and task backlog in `Workdir` — plus any further artifacts
  agreed in the interview (`VERSION` at `0.1.0` when using `release` rules,
  CI/release workflows, local `agents/*` files) — without overwriting existing
  files, and review the resulting diff before committing.
- Initial `AGENTS.md`: Hold only what the interview established (purpose,
  philosophy, and verification commands when known) with no architecture that
  is not yet designed, and keep it and any local `agents/*.md` rules free of
  compiled package dumps.
- Dynamic `.context.bundle` assembly: Compose `vitalio/agents-rules` bundles
  and rules dynamically in `.context.bundle` (followed by `file AGENTS.md` and
  any workspace status `cmd` directives) rather than running
  `context --compile` into `AGENTS.md` or local `agents/*.md` rules.
- Pure multi-repository orchestrator defaults: For coordinating repositories
  without in-repo application code or release tags, omit `VERSION` and the
  `release` rules and derive the bundle composition from the catalog
  (`context --list` descriptions and `let` parameters) instead of a fixed
  list.
