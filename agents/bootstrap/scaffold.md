# Description: Repository initialization, dynamic .context.bundle assembly, and compiled-dump prohibition for greenfield and existing repositories
- Dynamic `.context.bundle` assembly vs `--compile`: Configure root
  `.context.bundle` to compose `vitalio/agents-rules` bundles and rules
  dynamically (`bundle vitalio/agents-rules:core` first, agreed domain/adapter
  bundles and rules, and `file AGENTS.md`). Never run `context --compile` to
  dump compiled catalog rules into `AGENTS.md` or local `agents/*.md` (use
  `--compile` only when the user explicitly requests a standalone static
  export).
- Greenfield or existing-repository scaffold: Once the bootstrap structure is
  agreed with the user, create the target directory and initialize version
  control, `VERSION` (`0.1.0`), backlog, and CI/release workflows for
  greenfield projects, or preserve existing history and deliverables in an
  existing repository while writing only the agreed `.context.bundle`, concise
  `AGENTS.md`, local `agents/*` rules, and missing scaffold files before
  committing.
