# Description: Opt-in repository documentation structure (README.md vs AGENTS.md split and ownership, progressive disclosure, and docs/adr/)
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
- `AGENTS.md` ownership & escalation: Edit a project `AGENTS.md` only in
  `role=law`, except for its initial creation in `role=bootstrap`. Any other
  role that finds a needed change records a legislative (`role=law`) backlog
  task instead of editing, stating the problem, the evidence, and the proposed
  invariant in one sentence (no ready text):
  - Escalate only for: a new invariant or negative constraint that must
    survive any refactor and cannot be inferred from code, `README.md`, or
    help output; a changed boundary between components; a changed
    verification command; a stale or contradicting statement.
  - Never escalate: descriptions of how things work, lists of files or
    modules, feature descriptions, or records of single incidents.
