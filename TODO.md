### 🔎 [REVIEW] L54: Worker handles inconsistencies found during implementation

> - **Depends on:** `L53`
> - **Note:** Worker guidance covers unforeseen mismatches: complete and record, return to planner as NEW, or ask a short question unless the session declares no one can answer; catalog checks pass

Problem: a worker that finds a mismatch the planner or designer did not foresee has no guidance on what to do.

Required outcome, decided by whether the mismatch changes the agreed result:
- The task can be completed and the mismatch is external or does not change the agreed contract or acceptance criteria: complete the task and record the finding as a separate task.
- The task cannot be completed as written, or the fix would change an agreed contract or acceptance criteria: do not guess; return the task to the planner as NEW with a note stating the problem.
- Exception: when the session declares that someone can answer questions (a person or another agent) and the question is short, the worker may stop and ask; the outcome is recorded in the task card. By default every session is assumed to allow questions; a session may declare otherwise, which leaves only the first two options.

Acceptance criteria:
- Worker guidance states the three situations without duplicating the existing rule about out-of-scope findings.
- The catalog checks of the repository pass.

---

### 🎯 [NEXT] L61: Crystallization rule defines the vertical hierarchy of an audit pass

Problem: the crystallization rule requires a pass across the touched files and their vertical hierarchy but never defines what that hierarchy contains; the method is described only in `AGENTS.md`. During L54 this let a pass skip the handoff rules that act on the same task status.
Required outcome:
- `agents/core/crystallization.md` defines the vertical hierarchy without naming tools: the rules and bundles that load the touched rule or are loaded with it, its counterparts on other layers (core, role, adapters), every rule that acts on the same state or step as the change, and the project `AGENTS.md`.
- All files of the hierarchy are read in the session before the pass.
- The "Dynamic discovery & scoped vertical catalog audit" item in `AGENTS.md` keeps only the catalog-specific delta (discovery via `context --list` and `context --tree`) without restating the rule.
Acceptance criteria:
- The hierarchy is defined in one place, with no duplicated or contradicting text.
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

### 🎯 [NEXT] L60: Handoff rules do not close a task returned to a blocked state or to the planner

> - **Depends on:** `L59`

Problem: the handoff rules of all three vcs modes close any active task via `todo --done`, while a worker may return its task to a blocked state (`NEXT`) or to the planner (`NEW`). Such a task stays active in `TODO.md`, so a session following both rules can close a task it handed back. Found by a vertical audit during L54.
Required outcome:
- The handoff rules of the three vcs modes do not close a task that the worker returned to a blocked state or to the planner.
- No other text in the handoff rules changes, and no text is duplicated or contradicted.
Acceptance criteria:
- Under every vcs mode, a session that returns its task to a blocked state or to the planner ends without closing that task.
- The catalog checks of the repository pass.
- Bump: `PATCH`

---

### 🎯 [NEXT] L56: Claims about what rules or tools forbid or allow are backed by a quotation or a check

> - **Depends on:** `L54`

Problem: an agent stated that repository rules forbid an action without quoting the rule or testing the tool, and was wrong.

Required outcome: any statement that a rule, tool or check forbids or allows something is backed by a quotation of the rule or the result of a check in the same session; otherwise the agent says not verified. The guidance sits at the highest level where it applies to all roles and does not duplicate the existing inspect-before-guessing rule.

Acceptance criteria:
- The guidance is one short rule without duplicated or contradicting text.
- The catalog checks of the repository pass.
