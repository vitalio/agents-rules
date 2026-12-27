# Description: Child repository tasks are recorded in the owning backlog as general-terms drafts with self-contained bodies
- Owning-repository backlog: Never mutate child repository files directly from
  an orchestrator session — record tasks in the owning child repository's
  backlog instead, in general terms (what is needed and why) and in the
  not-ready (draft) status, never promoting them to the ready status.
- Child task body: Keep child repository task bodies self-contained within the
  child repository's `Workdir`: inline the user-agreed requirements (stated as
  behavior), the cross-repository contracts (what the interface promises, not
  how it is implemented), and acceptance criteria at the level of observable
  behavior, and never reference orchestrator or sibling repository names,
  paths, tasks, or `docs/adr/*.md` files. Leave file and module choice,
  internal structure, test layout, intra-project ordering, and readiness to
  the owning project's planner, so child task bodies carry no file or module
  names and no implementation steps.
