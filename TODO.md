### 🎯 [NEXT] L40: Add post-push GitHub Actions CI and release verification rules

- Update `agents/release/github-ci.md`:
  - Allow single-runner or OS-matrix `test` jobs (such as `[ubuntu-latest, macos-latest]`) in `.github/workflows/ci.yml` rather than wording the `test` runner strictly as `ubuntu-latest`-only.
  - Add a `Post-push CI & release verification` bullet: after pushing commits or an annotated `vX.Y.Z` release tag to a GitHub remote in a repository with `.github/workflows/` (when `gh` CLI is available and authenticated), verify that the triggered GitHub Actions run completes green (`gh run watch --exit-status` or `gh run list` / `gh run view`), and on `vX.Y.Z` tag pushes verify that the `release` job published the `vX.Y.Z` GitHub Release (`gh release view vX.Y.Z`). If remote CI fails or skips release publication, inspect the failed job logs and fix or record a blocking `B*` task rather than treating a fire-and-forget `git push` as verified delivery.
- Update `agents/adapters/todo-md/work-push.md` and `agents/adapters/todo-md/review-push.md`:
  - Require `vcs_mode=push` handoffs in repositories with `.github/workflows/` (especially when pushing an annotated `vX.Y.Z` release tag on transition to `DONE` under active `release` rules) to verify post-push remote CI completion and GitHub Release publication via `gh` when available before concluding the session, reporting or recording any remote CI failure immediately.
- Keep `agents/core/start.md` tool-agnostic (free of `gh` or provider-specific CLI names): clarify under `Start priority & instruction self-audit` that a failing or active external build/CI pipeline surfaced in session context or status checks takes precedence over starting a new task — warn or ask the user what to do first.
- Keep all `agents/**/*.md` lines `<= 80` columns with `# Description:` headers and zero decorative `**` outside code spans; verify via the CI catalog check in `.github/workflows/ci.yml`, `context --list`, and `todo --check`.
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
