### 🔎 [REVIEW] L58: Crystallization passes name their checks and the final report carries their result

> - **Note:** Crystallization passes now name the check behind each conclusion and the final report carries the pass results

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

### 🎯 [NEXT] L59: Handoff rules require a zero-findings crystallization pass in every vcs mode

Problem: the working-tree handoff rule and the diff-review rule gate closure on a crystallization audit that has printed a zero-findings pass, while the local commit and the commit-and-push handoff rules only say the diff passes the pre-commit diff audit and any loaded crystallization audit. In those two modes the gate can be read as satisfied by any audit, including one with findings. Found by a vertical audit during L58.
Required outcome:
- The local commit and the commit-and-push handoff rules gate the closure on a crystallization audit that has printed a zero-findings pass, with the same meaning as the working-tree handoff and diff-review rules.
- No other text in the handoff rules changes, and no text is duplicated or contradicted.
Acceptance criteria:
- All handoff rules of the three vcs modes and the diff-review rule describe the crystallization gate with the same condition.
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
