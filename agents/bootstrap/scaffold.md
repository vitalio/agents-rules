# Description: Repository initialization, dynamic .context.bundle assembly, and AGENTS.md boundaries for greenfield and existing repositories
- Dynamic `.context.bundle` assembly & `AGENTS.md` boundary: Configure root
  `.context.bundle` to compose `vitalio/agents-rules` bundles and rules
  dynamically (`bundle vitalio/agents-rules:core`, domain bundles/rules, and
  `file AGENTS.md`) rather than running `context --compile` into `AGENTS.md` by
  default. Keep `AGENTS.md` (and any agreed local `agents/*.md` rules) limited
  to concise project-specific rules, architecture, and constraints — never dump
  compiled catalog rules into `AGENTS.md`.
- Greenfield or existing-repository scaffold: Once the bootstrap structure is
  agreed with the user, create the target directory and initialize version
  control for greenfield projects (or preserve existing history and files in an
  existing repository), write `.context.bundle`, concise `AGENTS.md` (and any
  agreed local `agents/*` rules), `VERSION` (`0.1.0` if absent), and any agreed
  task backlog or CI/release workflows before committing.
