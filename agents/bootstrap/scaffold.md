# Description: Repository initialization, dynamic .context.bundle assembly, and AGENTS.md boundaries for greenfield and existing repositories
- Greenfield & existing-repository scaffold: Once the bootstrap questionnaire
  is agreed with the user, initialize version control and missing project
  files (`VERSION` at `0.1.0`, task backlog, and agreed CI/release workflows)
  in `Workdir` without overwriting existing repository files, and scaffold
  `.context.bundle`, `AGENTS.md`, and any agreed local `agents/*` files
  before committing.
- Dynamic `.context.bundle` assembly & `AGENTS.md` boundaries: Compose
  `vitalio/agents-rules` bundles and rules dynamically in `.context.bundle`
  (ending with `file AGENTS.md`) rather than running `context --compile` into
  `AGENTS.md` by default. Keep `AGENTS.md` and any local `agents/*.md` rules
  strictly limited to concise project-specific rules and constraints — never
  compiled package dumps.
