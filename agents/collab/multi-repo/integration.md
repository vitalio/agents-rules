# Description: Prerequisite-first execution order and milestone integration verification across repositories
- Execution order: Complete and verify prerequisite child repository tasks
  before advancing or closing dependent downstream tasks or the milestone task;
  a prerequisite counts as complete once `DONE` in its owning repository,
  after that repository's pre-push review and release gate.
- Milestone integration: Executing the unblocked milestone task verifies
  cross-repository integration (refreshing local package caches or command
  trust state when affected, running backlog checks, and syncing coordinating
  docs/ADRs), then archives it directly to `DONE` (`done_target=DONE`) without
  a second `REVIEW` stage. If verification uncovers a child-repository defect,
  record a follow-up task in the owning child repository's backlog, wire it
  into the milestone task's dependencies so the milestone returns to a blocked
  state, and commit (and push when a remote is configured) the child and
  coordinating backlogs rather than mutating child files directly.
