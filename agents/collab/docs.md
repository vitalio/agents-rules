# Description: Opt-in repository documentation structure (README.md vs AGENTS.md split, progressive disclosure, and docs/adr/)
- Documentation split (`README.md` vs `AGENTS.md`): Separate human-facing
  project reference in `README.md` from internal agent instructions in
  `AGENTS.md`. Keep `AGENTS.md` a concise delta guide of project-specific
  philosophy, invariants, negative constraints, and verification commands;
  route implementation detail to code docstrings, `README.md`, or `docs/adr/`,
  and never specify unimplemented backlog features in it.
- `README.md` progressive disclosure: Open `README.md` with a one-line purpose
  tagline and a concise high-level overview (plus a directory map in
  multi-component repositories) before installation or primary entry points,
  usage examples, and deeper reference sections.
- Architecture Decision Records (`docs/adr/`): When a design decision involves
  complex protocols, trade-offs, or multi-component rationale too detailed for
  `AGENTS.md`, record a concise ADR in `docs/adr/NNNN-<slug>.md` (context,
  decision, rejected alternatives, consequences) and reference relevant
  `docs/adr/*.md` paths in backticks in downstream tasks of the same
  repository.
