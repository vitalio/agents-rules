### 🔎 [REVIEW] L45: Export handoff mode variables to the session header

> - **Note:** Adapters export Done-Target, Vcs-Mode, and Review-Mode headers; README documents them

- Bump: `PATCH`
- Affected files: `agents/adapters/todo-md.bundle`, `agents/adapters/todo-md-lite.bundle`, `README.md` (variable and header reference), and the rule catalog checks of this repository if they list these bundles.
- Problem: `done_target` and the derived `vcs_mode` (and `review_mode`) decide which handoff rule is loaded (commit, push, or tree; auto or confirm review) but are never exported, so the session header omits them. An agent has to infer the effective mode from the rule texts or guess it; a session acted against its own `vcs_mode=commit` handoff rule and asked the user for values the bundle already determines.
- Change (bundles and docs only):
  1. Export `done_target` and `vcs_mode` from both todo-md adapter bundles, after the point where `vcs_mode` is derived, so the session header shows `Done-Target` and `Vcs-Mode` with the effective values; export `review_mode` from `todo-md.bundle` when it applies to the active role.
  2. Verify with `context` that the exported values are the derived ones (explicit parameter, default, and role/VCS-derived cases) and that nothing is exported when the variable is empty.
  3. Document the new header lines in `README.md` next to the variable descriptions, without duplicating the derivation rules.
- Out of scope: any change to the derivation logic itself or to the handoff rules.
- Acceptance criteria:
  - The session header of each adapter shows the effective handoff variables for `role=work|law|review` and `.vcs=git|cvs`.
  - `README.md` documents the headers; the repository's own verification checks (including the 80-column and rule catalog checks) pass.
