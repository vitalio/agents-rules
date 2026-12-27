### 🔎 [REVIEW] L60: Handoff rules do not close a task returned to a blocked state or to the planner

> - **Depends on:** `L59`
> - **Note:** Handoff rules of all three vcs modes no longer close a task returned to a blocked state or to the planner

Problem: the handoff rules of all three vcs modes close any active task via `todo --done`, while a worker may return its task to a blocked state (`NEXT`) or to the planner (`NEW`). Such a task stays active in `TODO.md`, so a session following both rules can close a task it handed back. Found by a vertical audit during L54.
Required outcome:
- The handoff rules of the three vcs modes do not close a task that the worker returned to a blocked state or to the planner.
- No other text in the handoff rules changes, and no text is duplicated or contradicted.
Acceptance criteria:
- Under every vcs mode, a session that returns its task to a blocked state or to the planner ends without closing that task.
- The catalog checks of the repository pass.
- Bump: `PATCH`
