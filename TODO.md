### 🎯 [NEXT] L47: Strengthen AGENTS.md authoring rules: no implementation details

Problem: project AGENTS.md files grew implementation details (source module and file names, function and class names, per-module responsibilities, step-by-step behavior). They go stale on refactors and duplicate code and README content. The existing documentation split rule forbids per-file inventories, but is too weak to prevent this.

Required (targets: agents/collab/docs.md and the AGENTS.md audit points in agents/role/law.md; keep rules at the highest valid level):
- Allowed in AGENTS.md: product and architectural philosophy, cross-file invariants, negative constraints, boundaries between components, and verification commands.
- Forbidden: names of source files, modules, functions, classes or private helpers; per-module responsibilities; algorithm or protocol walk-throughs; copies of README or --help content. Such detail belongs in code docstrings, README, or a docs/adr record.
- State the test: an invariant must stay true after any internal refactor that keeps behavior.
- Add AGENTS.md review criteria to the law role audit so every AGENTS.md edit is checked against the list.

Acceptance criteria:
- Rule text in the 1-4 imperative bullets format; catalog CI checks pass.
- No duplication with the existing documentation split rule (replace or tighten it).

---

### 🎯 [NEXT] L46: Orchestrator rule: wire intra-project dependencies when recording a batch of child tasks

Problem: the multi-repository rule says intra-project dependency chains live in the child repository backlog, but nothing requires the orchestrating agent to create them at the moment it records several tasks in one child repository. Tasks that edit the same files, tables or contracts were left without dependencies and showed as ready in parallel.

Required (target: agents/collab/multi-repo.md, extending the existing bullet about intra-project chains instead of adding a new one):
- When recording two or more tasks in one child repository, check them for shared artifacts (files, option or config tables, documented contracts) and wire dependencies inside that child backlog at creation time, ordering by the readiness of what each task needs.
- After a batch, list the child backlog and confirm no ready tasks remain that edit the same artifacts.
- The orchestrator backlog references only the end of each child chain.
- Check the vertical hierarchy (core, role, collab) for an existing backlog-hygiene rule and avoid duplicating it.

Acceptance criteria:
- The rule text stays within the 1-4 imperative bullets format and the catalog CI checks pass.
- No duplicated or contradicting rule elsewhere in agents/.

---

### ⚪ [NEW] L48: Review this repository AGENTS.md against the strengthened authoring rules

> - **Depends on:** `L47`

Review AGENTS.md of this repository after the AGENTS.md authoring rules are tightened: remove file, module and function names and any implementation walk-through; keep philosophy, invariants, negative constraints, boundaries and verification commands. Move needed detail into a docs/adr record or the rule files themselves.

Acceptance criteria:
- AGENTS.md contains no implementation inventories and no stale references.
- The catalog CI checks pass.

---

### ⚪ [NEW] L49: Orchestrator records child tasks in general terms as NEW and leaves details to the project planner

Principle: when an orchestrator records a task in a managed project backlog, it states what is needed and why, in general terms, and leaves the task as NEW. The planner inside the owning project has more context about that project; it refines the details, wires the dependencies inside the project, and promotes the task to NEXT.

Stays with the orchestrator (not left to the planner):
- Requirements the user has explicitly agreed (for example default behaviors and limits), stated as behavior.
- Contracts between repositories (names and meaning of options, entries or messages that two repositories must agree on), stated as what the interface promises, not how it is implemented.
- Acceptance criteria at the level of observable behavior.

Left to the project planner and executor: file and module choice, internal structure, test layout, ordering of tasks inside the project, and readiness (NEW to NEXT).

Required outcome: the orchestrator guidance and any conflicting guidance about task readiness and about the detail level of child task bodies agree with this principle, without duplicated or contradicting rules. Cross-repository dependency edges stay in the orchestrator backlog and may point at NEW tasks (they simply stay blocked until promotion).

Acceptance criteria:
- A child task written under the new guidance contains no file or module names and no implementation steps, is NEW, and still carries the agreed requirements and cross-repository contracts.
- No remaining rule demands file-level context in child task bodies or immediate NEXT status for orchestrator-created tasks.
- The catalog checks of the repository pass.
