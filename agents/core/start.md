# Description: Session start priority for unrelated uncommitted work or active/failing CI pipelines, and silent instruction conflict self-audit
- Start priority & instruction self-audit: Uncommitted local work belonging to
  the active session task (such as uncommitted deliverables under review or
  rework, or changes limited to project task-backlog files) is expected in-scope
  state — inspect, audit, or continue it directly without stopping to ask the
  user. Unrelated uncommitted work, or an active or unrelated failing external
  build/CI pipeline surfaced in session context or status checks (unless the
  active task is explicitly scoped to fixing that pipeline failure), takes
  precedence over starting a new task — warn or ask the user what to do first.
  On session start, silently check all active rules, tool instructions, and
  `AGENTS.md` sections in context for contradictions or conflicts with current
  workspace state; if any conflict or ambiguity is found, warn the user
  immediately before proceeding.
