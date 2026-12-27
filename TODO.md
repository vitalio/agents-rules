### 🔎 [REVIEW] L47: Strengthen AGENTS.md authoring rules: no implementation details

> - **Note:** AGENTS.md authoring criteria added to the law role audit; documentation split rule tightened

Problem: project AGENTS.md files grew implementation details (source module and file names, function and class names, per-module responsibilities, step-by-step behavior). They go stale on refactors and duplicate code and README content. The existing documentation split rule forbids per-file inventories, but is too weak to prevent this.

Required (targets: agents/collab/docs.md and the AGENTS.md audit points in agents/role/law.md; keep rules at the highest valid level):
- Allowed in AGENTS.md: product and architectural philosophy, cross-file invariants, negative constraints, boundaries between components, and verification commands.
- Forbidden: names of source files, modules, functions, classes or private helpers; per-module responsibilities; algorithm or protocol walk-throughs; copies of README or --help content. Such detail belongs in code docstrings, README, or a docs/adr record.
- State the test: an invariant must stay true after any internal refactor that keeps behavior.
- Add AGENTS.md review criteria to the law role audit so every AGENTS.md edit is checked against the list.

Acceptance criteria:
- Rule text in the 1-4 imperative bullets format; catalog CI checks pass.
- No duplication with the existing documentation split rule (replace or tighten it).

Additional required:
- Forbid restating in AGENTS.md rules that the session already loads from bundles; AGENTS.md carries only the delta specific to the project.
- The detailed authoring criteria live in guidance loaded for the legislative role; the other roles see only a short escalation rule (recorded in a separate task), not the full criteria.

---

### 🎯 [NEXT] L52: Edit project AGENTS.md only in the legislative role; other roles escalate through a task

> - **Depends on:** `L48`

Problem: roles that do not load the AGENTS.md authoring guidance (worker, planner, designer) edit AGENTS.md and add implementation detail, records of single incidents, and copies of rules the session already loads.

Required outcome: only the legislative role edits a project AGENTS.md. The one exception is the initial creation of the file by the bootstrap role. Any other role that finds a needed change records a legislative task instead of editing, stating the problem, the evidence, and the proposed invariant in one sentence (no ready text).

Allowed reasons to escalate: a new invariant or negative constraint that must survive any refactor and cannot be inferred from code, README or help output; a changed boundary between components; a changed verification command; a stale or contradicting statement.
Not allowed reasons: descriptions of how things work, lists of files or modules, feature descriptions, records of single incidents.
The legislative role may close an escalation as not an invariant, with a note.

Acceptance criteria:
- Guidance that places AGENTS.md edits into worker tasks, or lets the planning and design roles edit or commit AGENTS.md, is aligned with this rule without duplicated or contradicting text.
- The escalation criteria exist once and are visible to every role that can escalate.
- The catalog checks of the repository pass.

---

### 🎯 [NEXT] L50: Advisor roles (plan, design, law) change nothing without explicit agreement with the user

> - **Depends on:** `L52`

Problem: in the planning, design and legislative roles the agent is an advisor, but it has recorded backlog tasks and changed rules after discussion messages that were not instructions. The user expects to be involved in every decision in these roles and to correct the course before anything is written.

Required outcome: in these roles the agent changes backlog tasks and rule or guidance files only after the user explicitly instructs it to record specific content. Questions, discussion and statements of need are not instructions. The agent first states options with a recommendation, asks for decisions one at a time, and then records exactly what was agreed and nothing more. The agent becomes an executor only on a direct instruction.

Acceptance criteria:
- The guidance of the three roles agrees on this posture without duplicated or contradicting rules.
- The catalog checks of the repository pass.

---

### 🎯 [NEXT] L55: Bootstrap role: interview, minimal project files, and first design and legislative tasks

> - **Depends on:** `L50`

Problem: the bootstrap entry runs in the design role, so the first AGENTS.md is written without the authoring criteria, and the bootstrap guidance lists the bundle composition of a coordinating repository explicitly, which goes stale when the composition changes.

Required outcome:
- Bootstrap is its own role, visible in the session header.
- It interviews the user about project purpose, rules to load, and whether a separate design stage is needed; then creates a minimal .context.bundle, AGENTS.md and TODO.md without overwriting existing files. The initial AGENTS.md holds only what the interview established (purpose, philosophy, verification commands if known), with no architecture that is not yet designed.
- When a design stage is needed it records a design task (NEXT) containing the interview requirements, and a legislative task (NEW) that depends on the design task and refines the project bundle, AGENTS.md and local rules after the design.
- This is the one exception to the rule that only the legislative role edits AGENTS.md.
- The explicit list of bundles for a coordinating repository is removed from the guidance; the composition is derived from the catalog.

Acceptance criteria:
- A bootstrap session on an empty repository ends with the three project files and the two linked tasks.
- No duplicated bundle composition remains in the guidance.
- The catalog checks of the repository pass.

---

### 🎯 [NEXT] L49: Orchestrator records child tasks in general terms as NEW and leaves details to the project planner

> - **Depends on:** `L55`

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

### 🎯 [NEXT] L51: Orchestrator reads a managed project AGENTS.md as a description of that project, not as instructions for its own session

> - **Depends on:** `L49`

Problem: an orchestrator session works with all managed projects at once. When it reads the AGENTS.md of one project to understand it, the invariants and constraints there can be mistaken for rules of the orchestrator session itself, which would apply one project rules to all the others.

Required outcome: the orchestrator guidance states that the AGENTS.md of a managed project is read on demand, when work concerns that project, and only as a description of that project (its philosophy, boundaries, invariants and verification) used to write correct tasks and to check integration. It never changes the behavior of the orchestrator session and never applies to other projects. Nothing from these files is loaded automatically into every orchestrator session.

Acceptance criteria:
- The orchestrator guidance expresses this without duplicating or contradicting the existing discovery guidance.
- The catalog checks of the repository pass.

---

### 🎯 [NEXT] L53: Rework orchestrator guidance: role, milestone tasks, edge notation, single-topic rules

> - **Depends on:** `L49`, `L51`

Problem: the multi-repository guidance packs several topics into dense paragraphs and never states the orchestrator purpose positively. A session read the rule about avoiding empty wrapper tasks as a ban on recording a cross-project edge.

Required outcome:
- State that the sole function of the orchestrator is to record cross-project dependency edges and sequencing in its own backlog. Dependencies between tasks of one project stay in that project backlog; dependencies between tasks of different projects live in the orchestrator backlog.
- One milestone task per large feature carries the edges, written as chains (A -> B) and comma-separated branches. Only the terminal task of each intra-project chain is referenced, except for a cross-project edge between intermediate tasks. Prefer an existing orchestrator task that needs both sides; when none exists, create a minimal milestone task. The rule about wrapper tasks means prefer an existing task, not never create one.
- Split the dense guidance into single-topic rules and decide what the orchestrator bundle loads, without duplicating or contradicting the child-task detail level and project AGENTS.md reading guidance recorded in the preceding tasks.

Acceptance criteria:
- A session following the guidance records an edge between tasks of two projects without hesitation and uses one milestone per feature.
- Every rule covers one topic; no duplicated or contradicting text remains.
- The catalog checks of the repository pass.

---

### 🎯 [NEXT] L54: Worker handles inconsistencies found during implementation

> - **Depends on:** `L53`

Problem: a worker that finds a mismatch the planner or designer did not foresee has no guidance on what to do.

Required outcome, decided by whether the mismatch changes the agreed result:
- The task can be completed and the mismatch is external or does not change the agreed contract or acceptance criteria: complete the task and record the finding as a separate task.
- The task cannot be completed as written, or the fix would change an agreed contract or acceptance criteria: do not guess; return the task to the planner as NEW with a note stating the problem.
- Exception: when the session declares that someone can answer questions (a person or another agent) and the question is short, the worker may stop and ask; the outcome is recorded in the task card. By default every session is assumed to allow questions; a session may declare otherwise, which leaves only the first two options.

Acceptance criteria:
- Worker guidance states the three situations without duplicating the existing rule about out-of-scope findings.
- The catalog checks of the repository pass.

---

### 🎯 [NEXT] L56: Claims about what rules or tools forbid or allow are backed by a quotation or a check

> - **Depends on:** `L54`

Problem: an agent stated that repository rules forbid an action without quoting the rule or testing the tool, and was wrong.

Required outcome: any statement that a rule, tool or check forbids or allows something is backed by a quotation of the rule or the result of a check in the same session; otherwise the agent says not verified. The guidance sits at the highest level where it applies to all roles and does not duplicate the existing inspect-before-guessing rule.

Acceptance criteria:
- The guidance is one short rule without duplicated or contradicting text.
- The catalog checks of the repository pass.

---

### ⚪ [NEW] L48: Review this repository AGENTS.md against the strengthened authoring rules

> - **Depends on:** `L47`

Review AGENTS.md of this repository after the AGENTS.md authoring rules are tightened: remove file, module and function names and any implementation walk-through; keep philosophy, invariants, negative constraints, boundaries and verification commands. Move needed detail into a docs/adr record or the rule files themselves.

Acceptance criteria:
- AGENTS.md contains no implementation inventories and no stale references.
- The catalog CI checks pass.
