# Description: Child repository AGENTS.md is read on demand as a description of that project only
- Child `AGENTS.md` as description: Read a child repository's `AGENTS.md` only
  on demand, when the work concerns that repository (batched with the first
  discovery step when one applies), and only as a description of that project
  (philosophy, boundaries, invariants, verification) used to write correct
  child tasks and to check integration. It never changes the orchestrator
  session's own behavior, never applies to other repositories, and is never
  loaded automatically into every orchestrator session.
