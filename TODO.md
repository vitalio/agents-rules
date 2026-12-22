### 🔎 [REVIEW] L42: Remove synchronous post-push CI and release verification rules

> - **Depends on:** `L40`, `L41`
> - **Note:** Removed synchronous post-push CI and release verification rules from release/github-ci and adapters/todo-md while keeping start-of-session CI failure priority asynchronous

- Update `agents/release/github-ci.md`:
  - Remove the `Post-push CI & release verification` bullet completely (do not replace `gh run watch` with custom polling loops, `gh run list`, or post-push `gh release view` checks — pre-push local verification checks gate commits and tags before pushing, while remote CI and release workflows run asynchronously after push).
  - Remove `and post-push remote CI/release verification (gh)` from `# Description:` on line 1 while preserving the `.github/workflows/ci.yml` verification gate (including single-runner or OS-matrix `test` jobs and `VERSION` tag parity) and the tag-triggered GitHub Release job invariants.
- Update `agents/adapters/todo-md/review-push.md` and `agents/adapters/todo-md/work-push.md`:
  - Remove all post-push remote CI and release verification clauses (and coupled post-push failure remediation or follow-up task instructions) from both rule bodies and `# Description:` headers so `vcs_mode=push` handoffs conclude push delivery asynchronously once local verification checks and the remote push (including any annotated `vX.Y.Z` release tag push) succeed.
- Update `agents/adapters/todo-md/hygiene.md`:
  - Remove `post-push CI/release verification,` from the list of workflow handoff steps in `Task specification scope & handoff orthogonality`.
- Keep external CI failure handling strictly asynchronous in `agents/core/start.md`:
  - Preserve `Start priority & instruction self-audit` priority for active or unrelated failing external build/CI pipelines surfaced at the start of a later session while keeping `agents/core/` free of provider-specific CLI names.
- Acceptance criteria:
  - Audit `agents/**/*.md`, `agents/**/*.bundle` (`context --list`), `AGENTS.md`, `README.md`, and `.github/workflows/ci.yml` so zero stale references to synchronous post-push CI or release watching (`gh run watch`, post-push `gh release view`, `gh run list --commit`, or `Post-push CI & release verification`) remain in active rules, bundles, tests, or documentation.
  - Keep `# Description:` headers on line 1 accurate across modified rules, keep all `agents/**/*.md` lines `2..N` `<= 80` columns, and keep zero decorative `**` outside code spans.
  - The catalog validation script in `.github/workflows/ci.yml`, `context --list`, and `todo --check` pass with zero cross-layer duplication or boundary leaks.
- Bump: `PATCH`
