# Description: Cross-repository discovery (child AGENTS.md as description only), task decomposition, ADR and mutation boundaries, child backlog commits, one-way dependencies, and milestone acceptance
- Two-phase child-repository discovery & `AGENTS.md` reading: When a target or
  child repository's file tree is not yet present in session context, never
  guess internal file or rule paths — inspect the child repository's file tree,
  `<repo_dir>/AGENTS.md`, and active backlog in the first batched discovery step
  before reading specific internal files in the follow-up step. Read a child
  repository's `AGENTS.md` only on demand, when the work concerns that
  repository, and only as a description of that project (philosophy, boundaries,
  invariants, verification) used to write correct child tasks and to check
  integration: it never changes the orchestrator session's own behavior, never
  applies to other repositories, and is never loaded automatically into every
  orchestrator session.
- Owning-repository backlog, ADR & mutation boundary: Never mutate child
  repository files directly from an orchestrator session — record tasks in the
  owning child repository's backlog instead, in general terms (what is needed
  and why) and in the not-ready (draft) status, never promoting them to the
  ready status. Keep child repository task bodies self-contained within the
  child repository's `Workdir`: inline the user-agreed requirements (stated as
  behavior), the cross-repository contracts (what the interface promises, not
  how it is implemented), and acceptance criteria at the level of observable
  behavior, and never reference orchestrator or sibling repository names,
  paths, tasks, or `docs/adr/*.md` files inside a child repository's backlog
  prose. Leave file and module choice, internal structure, test layout,
  intra-project ordering, and readiness to the owning project's planner, so
  child task bodies carry no file or module names and no implementation steps.
  Keep single-repository ADRs inside that owning child repository's
  `docs/adr/`, and place cross-repository ADRs and their backlog references
  exclusively in the coordinating orchestrator repository.
- Orchestrator parent tracking & one-way dependency boundaries: When an
  initiative spans multiple repositories, record a parent task in the
  coordinating repository's backlog that links target child tasks and tracks
  overall integration and sequencing — avoiding a redundant intermediate
  wrapper task when an existing parent or downstream task in the coordinating
  repository already carries the cross-repository dependency chain and no
  separate orchestrator-level integration or documentation action is needed.
  Keep cross-repository dependency edges confined to the coordinating
  repository, where they may point at not-ready child tasks and keep the
  dependent blocked until promotion (standalone child repositories must remain
  self-contained without dependency references to sibling or parent
  repositories), and keep intra-project dependency chains inside the child
  repository's own backlog (referencing only the target child milestone in the
  orchestrator task rather than duplicating intra-project sequential edges
  inside cross-repository dependency lists).
- Child-repository backlog commits, workspace status audit & execution order:
  Whenever an orchestrator session records or updates tasks in child repository
  backlogs, commit (and push when a remote is configured) those backlog file
  changes in each modified child repository before committing the orchestrator
  repository's own backlog, and verify clean work-tree status across all
  orchestrated repositories before ending the session. Complete and verify
  prerequisite child repository tasks before advancing or closing dependent
  downstream tasks or the coordinating parent task: once prerequisite child
  repository tasks reach `DONE` (each having already passed its owning
  repository's pre-push review and release gate), executing the unblocked
  coordinating parent task verifies cross-repository integration (refreshing
  local package caches or command trust state when affected, running backlog
  checks, and syncing coordinating docs/ADRs); if integration verification
  uncovers a child-repository defect, record a follow-up task in the owning
  child repository's backlog, wire it into the parent task's dependencies so the
  parent returns to a blocked state, and commit (and push when a remote is
  configured) the child and coordinating backlogs rather than mutating child
  files directly; otherwise archive the coordinating parent task directly to
  `DONE` (`done_target=DONE`) without a second `REVIEW` stage.
