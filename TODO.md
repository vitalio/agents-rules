### 🔎 [REVIEW] L64: Move law doc-sync duty from core/edit into role/law

> - **Note:** Moved the law doc-sync duty out of core/edit into role/law; core rules no longer name a role

Problem: `agents/core/edit.md` (documentation sync bullet) carries a `role=law` parenthetical describing law's doc-sync duty, while `agents/role/law.md` defines law's scope. A role-specific delta inside a core rule breaks the rule that each operating role is consolidated in `agents/role/<role>.md`, and duplicating the duty across two files already caused wording drift ("local agent instructions" vs. shipped rule and bundle files). Impact: low; drift risk and needless prompt text for work and bootstrap sessions.

Scope: remove the `role=law` parenthetical from the "Documentation sync & same-step verification" bullet of `agents/core/edit.md`, and state in `agents/role/law.md` that law keeps dependent agent rules, bundles, and project agent instructions (including shipped ones) in sync within the same change; the exact wording is left to the law session.

Acceptance criteria:
- The documentation sync bullet in `agents/core/edit.md` names no role and keeps its role-invariant meaning (project documentation and user-facing specifications in sync, same-step verification).
- `agents/role/law.md` is the single place stating law's doc-sync duty over agent rules, bundles, and project agent instructions, including shipped ones, with no duplicated or conflicting text across `agents/core/` and `agents/role/`.
- `# Description:` headers of both files stay accurate, prose stays wrapped at ~80 columns, and `agents/core/` stays free of tool, OS, or VCS names.
- Catalog CI validation passes.

- Bump: PATCH
