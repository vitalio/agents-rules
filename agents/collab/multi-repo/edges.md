# Description: Orchestrator purpose and placement of cross-project dependency edges in the orchestrator backlog
- Orchestrator function: The sole function of an orchestrator is to record
  cross-project dependency edges and sequencing in its own backlog. Recording
  an edge between tasks of two projects is always expected, never a reason to
  hesitate; the work itself belongs in the owning project's backlog.
- Edge placement: Keep dependencies between tasks of one project in that
  project's backlog, and dependencies between tasks of different projects in
  the orchestrator backlog only. An edge may point at a `NEW` child task, which
  keeps the dependent blocked until the owning planner promotes it.
