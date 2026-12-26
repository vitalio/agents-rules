### 🎯 [NEXT] L49: Orchestrator records child tasks in general terms as NEW and leaves details to the project planner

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

---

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

### 🎯 [NEXT] L50: Advisor roles (plan, design, law) change nothing without explicit agreement with the user

> - **Depends on:** `L47`

Problem: in the planning, design and legislative roles the agent is an advisor, but it has recorded backlog tasks and changed rules after discussion messages that were not instructions. The user expects to be involved in every decision in these roles and to correct the course before anything is written.

Required outcome: in these roles the agent changes backlog tasks and rule or guidance files only after the user explicitly instructs it to record specific content. Questions, discussion and statements of need are not instructions. The agent first states options with a recommendation, asks for decisions one at a time, and then records exactly what was agreed and nothing more. The agent becomes an executor only on a direct instruction.

Acceptance criteria:
- The guidance of the three roles agrees on this posture without duplicated or contradicting rules.
- The catalog checks of the repository pass.

---

### 🎯 [NEXT] L51: Orchestrator reads a managed project AGENTS.md as a description of that project, not as instructions for its own session

> - **Depends on:** `L49`

Problem: an orchestrator session works with all managed projects at once. When it reads the AGENTS.md of one project to understand it, the invariants and constraints there can be mistaken for rules of the orchestrator session itself, which would apply one project rules to all the others.

Required outcome: the orchestrator guidance states that the AGENTS.md of a managed project is read on demand, when work concerns that project, and only as a description of that project (its philosophy, boundaries, invariants and verification) used to write correct tasks and to check integration. It never changes the behavior of the orchestrator session and never applies to other projects. Nothing from these files is loaded automatically into every orchestrator session.

Acceptance criteria:
- The orchestrator guidance expresses this without duplicating or contradicting the existing discovery guidance.
- The catalog checks of the repository pass.

---

### ⚪ [NEW] L48: Review this repository AGENTS.md against the strengthened authoring rules

> - **Depends on:** `L47`

Review AGENTS.md of this repository after the AGENTS.md authoring rules are tightened: remove file, module and function names and any implementation walk-through; keep philosophy, invariants, negative constraints, boundaries and verification commands. Move needed detail into a docs/adr record or the rule files themselves.

Acceptance criteria:
- AGENTS.md contains no implementation inventories and no stale references.
- The catalog CI checks pass.
