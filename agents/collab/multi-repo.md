# Description: Cross-repository discovery, task decomposition, ADR and mutation boundaries, child backlog commits, and one-way dependency rules
- Two-phase child-repository discovery: When a target or child repository's
  file tree is not yet present in session context, never guess internal file or
  rule paths — inspect the child repository's file tree, `<repo_dir>/AGENTS.md`,
  and active backlog in the first batched discovery step before reading
  specific internal files in the follow-up step.
- Owning-repository backlog, ADR & mutation boundary: Never mutate child
  repository files directly from an orchestrator session — record tasks in the
  owning child repository's backlog instead. Keep child repository task bodies
  100% self-contained within the child repository's `Workdir`: inline all
  specifications, acceptance criteria, file-level context, and contract
  details directly into the child task, and never reference orchestrator or
  sibling repository names, paths, tasks, or `docs/adr/*.md` files inside a
  child repository's `TODO.md` prose. Keep single-repository ADRs inside that
  owning child repository's `docs/adr/`, and place cross-repository ADRs and
  their `TODO.md` references exclusively in the coordinating orchestrator
  repository.
- Orchestrator parent tracking & one-way dependency boundaries: When an
  initiative spans multiple repositories, record a parent task in the
  coordinating repository's backlog that links target child tasks and tracks
  overall integration and sequencing. Keep cross-repository dependency edges
  confined to the coordinating repository (standalone child repositories must
  remain self-contained without dependency references to sibling or parent
  repositories), and keep intra-project dependency chains inside the child
  repository's own backlog (referencing only the target child milestone in the
  orchestrator task rather than duplicating intra-project sequential edges
  inside cross-repository dependency lists).
- Child-repository backlog commits, workspace status audit & execution order:
  Whenever an orchestrator session records or updates tasks in child repository
  backlogs (`TODO.md` / `TODO_ARCHIVE.md`), commit (and push when a remote is
  configured) those backlog file changes in each modified child repository
  before committing the orchestrator repository's own backlog, and verify clean
  work-tree status across all orchestrated repositories before ending the
  session. Complete and verify prerequisite child repository tasks before
  advancing or closing dependent downstream tasks or the coordinating parent
  task.
