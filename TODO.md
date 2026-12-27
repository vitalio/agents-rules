### 🔎 [REVIEW] L53: Rework orchestrator guidance: role, milestone tasks, edge notation, single-topic rules

> - **Depends on:** `L49`, `L51`
> - **Note:** Orchestrator guidance split into single-topic rules; orchestrator function, milestone tasks, and edge notation stated; duplicated and lifecycle-dictating text removed and the blocked-state return rule restored after repeated crystallization passes; catalog checks pass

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

### 🎯 [NEXT] L58: Crystallization passes name their checks and the final report carries their result

Problem: the crystallization rule does not require a pass to show how each part was checked, so a formal pass with three headings and no evidence satisfies it. Conclusions such as no findings or a claim that a layer no longer mentions a topic were stated without a command output or a quoted line, and were wrong. The result of the pass is also not required in the final report.
Required outcome:
- Each of the three parts of a crystallization pass names the check behind its conclusion: an output of a command run after the last edit, or a quotation of the read line. A statement that there are no findings is valid only together with the named check.
- The final report of a session that ran crystallization passes carries the result of the last zero-findings pass and the findings of the earlier passes.
- The guidance stays in the crystallization rule as separate single-topic bullets, without duplicating or contradicting the loaded end-of-session summary, legislative role and diff-review rules.
Acceptance criteria:
- A pass written under the new guidance cannot state no findings without naming a check.
- Every rule covers one topic; no duplicated or contradicting text remains.
- The catalog checks of the repository pass.
- Bump: `PATCH`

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
