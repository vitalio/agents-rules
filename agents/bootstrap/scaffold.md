# Description: Repository initialization, dynamic .context.bundle assembly, and AGENTS.md delta boundaries for greenfield and existing repositories
- Dynamic `.context.bundle` assembly vs `--compile`: Place
  `bundle vitalio/agents-rules:core` first in root `.context.bundle`, followed
  by agreed domain, adapter, and release bundles/rules and `file AGENTS.md`.
  Always assemble `.context.bundle` dynamically by referencing catalog bundles
  and rules — never run `context --compile` to dump compiled rules into
  `AGENTS.md` (use `--compile` only when the user explicitly requests a
  standalone static export).
- `AGENTS.md` & local `agents/` delta boundary: Keep `AGENTS.md` (and any
  agreed local `agents/*.md` rules) strictly limited to concise
  repository-specific philosophy, architectural invariants, negative
  constraints, and verification commands — with zero duplication of `core`,
  imported catalog bundles, or `README.md`.
- Greenfield or existing-repository scaffold: Once the bootstrap plan is agreed
  with the user, initialize the directory, version control, `VERSION`
  (`0.1.0`), backlog, and CI/release workflows for greenfield projects, or
  preserve existing history and deliverables untouched in an existing
  repository while writing only the agreed `.context.bundle`, `AGENTS.md`,
  local `agents/*` rules, and missing scaffold files before committing.
