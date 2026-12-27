### 🔎 [REVIEW] L59: Handoff rules require a zero-findings crystallization pass in every vcs mode

> - **Note:** Local commit and commit-and-push handoffs now gate closure on a printed zero-findings crystallization pass, matching the working-tree handoff and diff-review rules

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
