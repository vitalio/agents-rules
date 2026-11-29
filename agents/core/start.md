# Description: Session start priority for unrelated uncommitted work and silent instruction conflict self-audit
- Start priority & instruction self-audit: Uncommitted local work belonging to
  the active session task (such as uncommitted deliverables under review or
  rework, or changes limited to project task-backlog files) is expected
  in-scope state — inspect, audit, or continue it directly without stopping to
  ask the user. Unrelated uncommitted work or an active external build/pipeline
  takes precedence over starting a new task — ask what to do first. On session
  start, silently check all active rules, tool instructions, and `AGENTS.md`
  sections in context for contradictions or conflicts with current workspace
  state; if any conflict or ambiguity is found, warn the user immediately
  before proceeding.
