### 🔎 [REVIEW] L40: Add post-push GitHub Actions CI and release verification rules

> - **Note:** Add post-push CI/release verification rules, OS-matrix CI runner support, provider-agnostic todo-md push checks, and core start pipeline priority

- Update `agents/release/github-ci.md`:
  - Allow single-runner or OS-matrix `test` jobs (such as `[ubuntu-latest, macos-latest]`) in `.github/workflows/ci.yml` rather than wording the `test` runner strictly as `ubuntu-latest`-only.
  - Add a `Post-push CI & release verification` bullet: after pushing commits or an annotated `vX.Y.Z` release tag to a GitHub remote in a repository with `.github/workflows/` (when `gh` CLI is available and authenticated; if unavailable or unauthenticated, state in the completion summary that remote CI verification was skipped), resolve the newly triggered workflow run ID(s) for the pushed commit SHA via `gh run list --commit <sha>` (waiting briefly if not yet registered, and including the `vX.Y.Z` tag run on release pushes where atomic branch-and-tag pushes trigger separate branch and tag runs), verify completion via non-interactive `gh run watch <run-id> --exit-status`, and on `vX.Y.Z` tag pushes verify GitHub Release publication via `gh release view vX.Y.Z`. If remote CI fails or skips release publication, inspect failed logs via `gh run view <run-id> --log-failed` and resolve the failure in a new commit within active role authority (never rewriting pushed history or moving an already-pushed `vX.Y.Z` tag without explicit user approval) or record a blocking follow-up backlog task and report the failure immediately rather than treating a fire-and-forget `git push` as verified delivery (keeping `agents/release/github-ci.md` free of `todo-md`-specific task prefixes).
- Update `agents/adapters/todo-md/work-push.md` and `agents/adapters/todo-md/review-push.md`:
  - Keep `adapters/todo-md/*` provider-agnostic (without duplicating `.github/workflows/`, GitHub Release, or `gh` CLI mechanics from `agents/release/github-ci.md`): require `vcs_mode=push` handoffs (especially when pushing an annotated `vX.Y.Z` release tag on transition to `DONE` under active `release` rules) to verify any configured post-push remote CI and release checks before concluding the session — resolving in-scope failures in a follow-up commit within active role authority (in `role=work` or `role=law`, without rewriting pushed commits or tags) or recording a blocking follow-up task via `{{cmd:todo}} --add` (required in `role=review`, where deliverables are not modified) and reporting any remote failure immediately.
- Update `agents/core/start.md`:
  - Keep `agents/core/start.md` tool-agnostic (free of `gh` or provider-specific CLI names): clarify under `Start priority & instruction self-audit` that an active or unrelated failing external build/CI pipeline surfaced in session context or status checks takes precedence over starting a new task — warn or ask the user what to do first (without self-blocking a task explicitly scoped to fixing that pipeline failure).
- Acceptance criteria:
  - Update `# Description:` headers on line 1 where rule scope changed, keep all `agents/**/*.md` lines `2..N` `<= 80` columns with zero decorative `**` outside code spans, and verify zero cross-layer duplication or boundary leaks via the CI catalog check in `.github/workflows/ci.yml`, `context --list`, and `todo --check`.
- Bump: `MINOR`

---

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
