### 🔎 [REVIEW] L64: Align law doc-sync wording in core/edit with shipped rule scope

> - **Note:** Reworded the role=law doc-sync parenthetical in core/edit to cover agent rules, bundles, and project agent instructions, including shipped ones

Problem: `agents/core/edit.md` (documentation sync bullet) still says that `role=law` keeps "local agent instructions" in sync, while `agents/role/law.md` now covers shipped rule and bundle files too. The "local" qualifier reads as narrowing law's doc-sync duty to non-shipped instructions. Impact: low; wording drift that may make law sessions skip syncing docs for shipped rule changes.

Scope: reword the `role=law` parenthetical in the "Documentation sync & same-step verification" bullet of `agents/core/edit.md`; the exact wording is left to the law session.

Acceptance criteria:
- The bullet no longer restricts law's doc-sync duty to local instructions and its scope matches `agents/role/law.md` (agent rules, bundles, and project agent instructions, including shipped ones), with no duplicated or conflicting text between the two files.
- The `# Description:` header stays accurate, prose stays wrapped at ~80 columns, and `agents/core/` stays free of tool, OS, or VCS names.
- Catalog CI validation passes.

- Bump: PATCH
