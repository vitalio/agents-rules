# Description: Child repository backlog commits before the orchestrator backlog commit and clean work-tree status across repositories
- Child backlog commits: Whenever an orchestrator session records or updates
  tasks in child repository backlogs, commit (and push when a remote is
  configured) those backlog file changes in each modified child repository
  before committing the orchestrator repository's own backlog, and verify
  clean work-tree status across all orchestrated repositories before ending
  the session.
