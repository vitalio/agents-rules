### 🔎 [REVIEW] L51: Orchestrator reads a managed project AGENTS.md as a description of that project, not as instructions for its own session

> - **Depends on:** `L49`
> - **Note:** Orchestrator guidance: a managed project AGENTS.md is read on demand and only as a description of that project; recorded in collab/multi-repo discovery rule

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
