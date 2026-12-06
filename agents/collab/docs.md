# Description: Opt-in repository documentation structure (README.md vs AGENTS.md split, progressive disclosure, and docs/adr/)
- Documentation split (`README.md` vs `AGENTS.md`): Separate human-facing
  project reference from internal agent instructions. Use `README.md` for
  purpose, architecture or public interfaces, installation or entry points,
  configuration, and usage examples. Keep `AGENTS.md` a concise internal delta
  guide covering the project's core product and architectural philosophy,
  cross-file invariants, negative constraints, and verification steps that an
  agent cannot infer from `context --tree` or `-h`/`--help` — without per-file
  `src/` or `tests/` inventories, private helper lists, CLI `-h`/`--help` or
  `README.md` tutorial/reference-table duplication, or unimplemented backlog
  feature specs.
- `README.md` progressive disclosure: Open `README.md` with a one-line purpose
  tagline and a concise high-level overview (plus a directory map in
  multi-component repositories) before presenting primary entry points or
  scenario-grouped usage examples and deeper reference sections.
- Architecture Decision Records (`docs/adr/`): When a design decision involves
  complex protocols, trade-offs, or multi-component rationale too detailed for
  `AGENTS.md`, record a concise ADR in `docs/adr/NNNN-<slug>.md` (context,
  decision, rejected alternatives, consequences) and reference relevant
  `docs/adr/*.md` paths in backticks in downstream tasks of the same
  repository.
