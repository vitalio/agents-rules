# Description: Repository initialization, dynamic .context.bundle assembly, non-code orchestrator defaults, and AGENTS.md boundaries
- Greenfield & existing-repository scaffold: Once the bootstrap questionnaire
  is agreed with the user, initialize version control and missing project
  files (task backlog, `VERSION` at `0.1.0` when using `release` rules, and
  agreed CI/release workflows) in `Workdir` without overwriting existing
  repository files, and scaffold `.context.bundle`, `AGENTS.md`, and any agreed
  local `agents/*` files before committing.
- Dynamic `.context.bundle` assembly & `AGENTS.md` boundaries: Compose
  `vitalio/agents-rules` bundles and rules dynamically in `.context.bundle`
  (followed by `file AGENTS.md` and any workspace status `cmd` directives)
  rather than running `context --compile` into `AGENTS.md` by default. Keep
  `AGENTS.md` and any local `agents/*.md` rules strictly limited to concise
  project-specific rules and constraints — never compiled package dumps.
- Pure multi-repository orchestrator defaults: For coordinating repositories
  without in-repo application code or release tags, omit `VERSION` and
  `vitalio/agents-rules:release` and compose
  `bundle vitalio/agents-rules:core code=0`,
  `bundle vitalio/agents-rules:orchestrator`, and
  `bundle vitalio/agents-rules:adapters/todo-md done_target=DONE` (alongside
  `rule vitalio/agents-rules:collab/commits`,
  `rule vitalio/agents-rules:collab/docs`, `file AGENTS.md`, and workspace
  status commands such as `cmd todo --projects` and `cmd git status -sb`).
