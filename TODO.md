### 🎯 [NEXT] L41: Forbid hardcoded target versions in tasks and keep task specs orthogonal to VCS handoff bricks

> - **Depends on:** `L40`

- Update `agents/core/ssot.md`:
  - Extend `Single source of truth & DRY` from `files, templates, or documentation` to `files, templates, plans, tasks, or documentation`, explicitly forbidding precomputing or hardcoding target release versions ahead of release while keeping `agents/core/ssot.md` free of tool, VCS, or SemVer-specific terms.
- Update `agents/adapters/todo-md/hygiene.md`:
  - Require task bodies and `Acceptance criteria` to stay scoped to deliverable behavior and local verification checks inside `Workdir` — never embedding VCS commit, release-tagging, remote-push, or post-push CI/review handoff steps governed by active workflow handoff bricks (`done_target`, `vcs_mode`, `work-*`, `review-*`, `release/*`).
- Audit `agents/release/semver.md` against `agents/core/ssot.md` and `agents/adapters/todo-md/hygiene.md`:
  - Keep `agents/release/semver.md` strictly focused on the SemVer delta (`VERSION` as canonical version source, `PATCH` / `MINOR` / `MAJOR` bump-level notation, and dynamic version computation on release commits) with zero duplicated SSOT or handoff prose across layers.
- Acceptance criteria:
  - All `agents/**/*.md` lines `2..N` stay `<= 80` columns with `# Description:` headers on line 1 and zero decorative `**` outside code spans.
  - The catalog validation script in `.github/workflows/ci.yml`, `context --list`, and `todo --check` pass with zero cross-layer duplication or boundary leaks.
- Bump: `PATCH`
