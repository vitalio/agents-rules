### 🔎 [REVIEW] L66: Include full text of touched files in the crystallization vertical hierarchy

> - **Note:** Vertical hierarchy now includes the full current text of each touched file, not only its diff

Problem: the `Vertical hierarchy` bullet in `agents/core/crystallization.md`
lists the bundles, cross-layer counterparts, same-step rules, and the project
`AGENTS.md` around a touched file, but not the touched file itself, so an audit
pass can be run on the diff hunks alone and miss duplication or contradiction
with the untouched parts of the same rule or `AGENTS.md` file.

Change: extend the `Vertical hierarchy` bullet of `agents/core/crystallization.md`
so the hierarchy starts with the full current text of every touched file, not
only its diff, keeping the existing "Read every file of the hierarchy" sentence
as the single read requirement.

Acceptance criteria:
- `agents/core/crystallization.md` states that the vertical hierarchy includes
  the full current text of each touched file, in one sentence or clause, without
  duplicating the requirement in `agents/role/law.md` or other files.
- The file keeps its `# Description:` header accurate and stays within the
  1-4 bullet format of `agents/role/law.md`.
- `README.md` wording about the crystallization audit stays consistent (update
  only if it describes the hierarchy scope).
- Catalog CI validation passes.

- Bump: PATCH

---

### 🎯 [NEXT] L67: Load the crystallization audit in the review role for rule and AGENTS.md changes

> - **Depends on:** `L66`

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
