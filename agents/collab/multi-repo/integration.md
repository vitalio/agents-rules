# Description: Prerequisite-first execution order and milestone integration verification across repositories
- Execution order: Complete and verify prerequisite child repository tasks
  before advancing or closing dependent downstream tasks or the milestone task;
  a prerequisite counts as complete once `DONE` in its owning repository,
  after that repository's pre-push review and release gate.
- Milestone integration: When the prerequisites of a milestone task are
  complete, verify cross-repository integration as part of executing it,
  alongside any work the task already carries (refreshing local package caches
  or command trust state when affected, running backlog checks, and syncing
  coordinating docs/ADRs). If verification uncovers a child-repository defect,
  record a follow-up task in the owning child repository's backlog, wire it
  into the milestone task's dependencies, and return the milestone from active
  work to its ready (blocked) state.
