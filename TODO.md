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

---

### 🎯 [NEXT] L65: Route agent rule edits from work role to law

Problem: `agents/role/work.md` has no explicit constraint that `role=work` must not edit agent rules, bundles, or project agent instructions and must record a `role=law` task instead. The explicit "only law edits" rule exists only for `AGENTS.md` in the opt-in `agents/collab/docs.md`, and the `L` prefix routing in `agents/adapters/todo-md/backlog.md` is not loaded for `role=work`. Delegation currently relies on the planner splitting tasks upfront (`agents/role/plan.md`) and on review catching drift (`agents/role/review.md`). Impact: low; a work session on a task that did not pass through the planner may edit a rule or bundle next to the code instead of escalating it.

Scope: add one constraint to `agents/role/work.md` that work never edits agent rules, bundles, bundle composition, or project agent instructions (local or shipped) and records a `role=law` backlog task instead; check whether the `AGENTS.md` escalation in `agents/collab/docs.md` then duplicates it and resolve any duplication; the exact wording is left to the law session.

Acceptance criteria:
- `agents/role/work.md` states the constraint once, consistent with the law routing in `agents/role/plan.md` and the law scope in `agents/role/law.md`, without naming tools, OS, or VCS.
- No duplicated or conflicting delegation text remains between `agents/role/work.md` and `agents/collab/docs.md`; the `AGENTS.md` escalation triage (escalate only / never escalate) stays intact.
- `# Description:` headers stay accurate, `agents/role/work.md` keeps at most 4 top-level bullets, and prose stays wrapped at ~80 columns.
- Catalog CI validation passes.

- Bump: PATCH
