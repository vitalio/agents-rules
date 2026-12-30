### ⚪ [NEW] L64: Align law doc-sync wording in core/edit with shipped rule scope

Problem: `agents/core/edit.md` (documentation sync bullet) still says that `role=law` keeps "local agent instructions" in sync, while `agents/role/law.md` now covers shipped rule and bundle files too. The "local" qualifier reads as narrowing law's doc-sync duty to non-shipped instructions. Impact: low; wording drift that may make law sessions skip syncing docs for shipped rule changes.

- Bump: PATCH
