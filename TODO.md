### 🔎 [REVIEW] L67: Load the crystallization audit in the review role for rule and AGENTS.md changes

> - **Depends on:** `L66`
> - **Note:** core/crystallization now loads for role=review; trigger and audit loop cover a read-only pass on the delivered diff before the review disposition

Problem: `agents/core.bundle` loads `core/crystallization` only under
`if role=law|bootstrap`, so a reviewer auditing a change to rules, bundles, or
`AGENTS.md` is not required to read the vertical hierarchy or check it for
duplication and contradiction; `agents/role/review.md` Stage 1 only asks for
generic cross-layer consistency.

Change: load `core/crystallization` for `role=review` in `agents/core.bundle`
and adjust the trigger wording of `agents/core/crystallization.md` (currently
"After every edit step on rules, bundles, or `AGENTS.md`") so it also applies,
read-only, when reviewing such changes, without duplicating the audit text in
`agents/role/review.md`.

Acceptance criteria:
- `agents/core.bundle` loads `core/crystallization` when `role=review`, keeping
  `core/agents-md` gating and the role-invariant-first rule order intact.
- `agents/core/crystallization.md` states when the audit runs in review (on the
  delivered diff of rule, bundle, or `AGENTS.md` changes) and its edit-loop
  bullets stay valid for a read-only role.
- `agents/role/review.md` and `README.md` stay consistent with the new gating
  (update only where they describe which roles run the audit).
- Catalog CI validation passes.

- Bump: PATCH
