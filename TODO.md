### 🔎 [REVIEW] L41: Forbid hardcoded target versions in tasks and keep task specs orthogonal to VCS handoff bricks

> - **Depends on:** `L40`
> - **Note:** Extended core/ssot against precomputed target versions, kept todo-md task specs handoff-orthogonal in hygiene, and stripped SSOT/todo-md leaks from release/semver

- Update `agents/core/ssot.md`:
  - Extend `Single source of truth & DRY` from `files, templates, or documentation` to `files, templates, plans, tasks, or documentation`, explicitly forbidding precomputing or hardcoding target release versions ahead of release while keeping `agents/core/ssot.md` free of tool, VCS, or SemVer-specific terms.
- Update `agents/adapters/todo-md/hygiene.md`:
  - Require task bodies and `Acceptance criteria` to stay scoped to target deliverable or rule changes and local verification checks inside `Workdir` (allowing declarative release-bump metadata when `release` rules apply, or cross-repository milestone checks when multi-repository orchestration rules apply, without leaking SemVer bump keywords into `hygiene.md`) — never embedding imperative VCS commit, version-bump or release-tagging, remote-push, post-push CI/release verification, or `REVIEW`/`DONE` disposition steps governed by `done_target`, `vcs_mode`, and active `release` rules, and keeping rendered rule prose free of internal `agents-rules` file globs (`work-*`, `review-*`, `release/*`).
- Audit `agents/release/semver.md` against `agents/core/ssot.md`, `agents/core/diff-review.md`, and `agents/adapters/todo-md/*`:
  - Keep `agents/release/semver.md` strictly focused on the SemVer delta (`VERSION` as canonical SemVer source, `PATCH` / `MINOR` / `MAJOR` and optional `PRE-RELEASE` bump notation ahead of release, and dynamic `VERSION` computation inside the guarded release-commit step so the annotated `vX.Y.Z` tag points to the release commit without an extra diff-review round-trip) — removing duplicated SSOT prose and stripping `todo-md`-specific status, handoff, and backlog-staging leaks (`transitions to DONE`, `working-tree handoffs`, `stage any in-repo task-backlog updates`).
- Acceptance criteria:
  - Update `# Description:` headers on line 1 where rule scope changed, keep all `agents/**/*.md` lines `2..N` `<= 80` columns, and keep zero decorative `**` outside code spans.
  - The catalog validation script in `.github/workflows/ci.yml`, `context --list`, and `todo --check` pass with zero cross-layer duplication or boundary leaks.
- Bump: `PATCH`
