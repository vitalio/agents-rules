### ✅ [DONE] L42: Remove synchronous post-push CI and release verification rules

> - **Depends on:** `L40`, `L41`
> - **Note:** 2026-12-22, Verified removal of synchronous post-push CI and release verification rules across release/github-ci and adapters/todo-md; CI catalog validation, context --list, and todo --check pass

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

---

### ✅ [DONE] L41: Forbid hardcoded target versions in tasks and keep task specs orthogonal to VCS handoff bricks

> - **Depends on:** `L40`
> - **Note:** 2026-12-22, Verified L41: SSOT forbids precomputed target release versions, todo-md/hygiene enforces handoff-orthogonal task specs, and release/semver stays strictly within SemVer delta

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

---

### ✅ [DONE] L40: Add post-push GitHub Actions CI and release verification rules

> - **Note:** 2026-12-22, Verified post-push CI/release verification rules, OS-matrix CI runner support, provider-agnostic todo-md push checks, and core start pipeline priority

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

### ✅ [DONE] L39: Align orchestrator milestone acceptance, work hygiene, and non-code orchestrator defaults

> - **Note:** 2026-12-21, verified: orchestrator milestone acceptance, work hygiene loading across todo-md bundles, and non-code orchestrator defaults pass CI and cross-role checks

- Update `agents/collab/multi-repo.md`:
  - Under `Orchestrator parent tracking & one-way dependency boundaries`, clarify that when an existing parent or downstream task in the coordinating repository already carries the cross-repository dependency chain and no separate orchestrator-level integration or documentation action is needed, avoid creating a redundant intermediate wrapper task.
  - Under `Child-repository backlog commits, workspace status audit & execution order`, specify orchestrator parent-milestone acceptance and closure: once prerequisite child repository tasks reach `DONE` (each having already passed its owning repository's pre-push review and release gate), executing the unblocked coordinating parent task verifies cross-repository integration (refreshing local package caches or command trust state when affected, running backlog checks, and syncing coordinating docs/ADRs); if integration verification uncovers a child-repository defect, record a follow-up task in the owning child repository's backlog, wire it into the parent task's dependencies so the parent returns to a blocked state, and commit/push child and coordinating backlogs rather than mutating child files directly; otherwise archive the coordinating parent task directly to `DONE` (`done_target=DONE`) without a second `REVIEW` stage.
- Update `agents/adapters/todo-md.bundle` (and consolidate the separate `if role=work` and `if role=plan|design|review|law` `hygiene` guards in `agents/adapters/todo-md-lite.bundle`) so `rule adapters/todo-md/hygiene` loads under `if role=work|plan|design|review|law`, ensuring `role=work` sessions follow readiness, dependency wiring, and `{{cmd:todo}} --check` validation when recording out-of-scope or child-backlog tasks, and align `agents/adapters/todo-md/work.md` so recording unrelated out-of-scope findings as unlinked `NEW` tasks does not conflict with wiring newly discovered child prerequisite tasks via `--depends` during orchestrator milestone verification.
- Update `agents/bootstrap/scaffold.md` and `README.md` (`Usage in .context.bundle`) to document the standard bundle composition for pure multi-repository orchestrator repositories without in-repo application code or release tags (`bundle vitalio/agents-rules:core code=0`, `bundle vitalio/agents-rules:orchestrator`, and `bundle vitalio/agents-rules:adapters/todo-md done_target=DONE`, alongside `collab/commits`, `collab/docs`, `file AGENTS.md`, `cmd todo --projects`, and `cmd git status -sb` in the `README.md` example).
- Keep all `agents/**/*.md` lines `<= 80` columns with `# Description:` headers and zero decorative `**` outside code spans; verify via the CI catalog check in `.github/workflows/ci.yml`, `context --list`, and `todo --check`.
- Bump: `MINOR`

---

### ✅ [DONE] L37: Route L* tasks through plan, law, and pre-push REVIEW handoff bricks

> - **Note:** 2026-12-21, Verified L* plan/law/review role routing, configurable work/law handoff bricks, backlog closure split, and README sync

- Update role resolution in `agents/adapters/todo-md.bundle` so `NEW`, `QUESTION`, and `HOLD` `L*` tasks route to `role=plan`, `WIP` and `NEXT` `L*` tasks route to `role=law`, and `REVIEW` `L*` tasks route to `role=review`:
  - Order the chain as: `if todo_md.role` -> `else if todo_md.status=REVIEW` (`role=review`) -> `else if todo_md.prefix=D` (`role=design`) -> `else if todo_md.status=WIP|NEXT and todo_md.prefix=L` (`role=law`) -> `else if todo_md.status=WIP|NEXT` (`role=work`) -> `else if todo_md.status=NEW|QUESTION|HOLD` (`role=plan`) -> `else if .piped` (`role=plan`).
- Extend the configurable `done_target` / `vcs_mode` handoff block in `agents/adapters/todo-md.bundle` (and `agents/adapters/todo-md-lite.bundle`) from `if role=work` to `if role=work|law` so `role=law` shares `vcs_mode` resolution (`tree` on `.vcs=cvs`, `push` when `done_target=DONE`, `commit` otherwise) and loads `adapters/todo-md/work` plus `adapters/todo-md/work-{tree,commit,push}` while keeping `adapters/todo-md/hygiene` and `adapters/todo-md/backlog` active for `if role=plan|design|review|law`.
- Remove the single-step `role=law` direct-archive, `VERSION` bump, tag, and push sentence from `agents/adapters/todo-md/backlog.md`, scoping that closure rule strictly to `role=design` and `role=plan` (`D*` task closure and agreed `docs/adr/`, `AGENTS.md`, and `TODO*.md` updates), and refine `# Description:` and wording in `agents/adapters/todo-md/work.md`, `work-commit.md`, `work-push.md`, and `work-tree.md` to cover both `role=work` and `role=law` (preserving `<= 80` columns and zero decorative `**` outside inline code).
- Sync `README.md` (`Operating Roles` auto-selection descriptions for `plan` and `law`, and `Bundle Parameters` descriptions for `done_target` and `vcs_mode` covering `role=work` and `role=law`).
- Run the CI catalog validator from `.github/workflows/ci.yml`, `context --list`, and `todo --check`; close this task via the pre-review handoff (`todo --done <ID>` to `🔎 [REVIEW]` + local commit without `VERSION` bump, tag, or `git push`) so `role=review` performs the review gate and release.
- Bump: `MINOR`

---

### ✅ [DONE] L38: Deduplicate README layout rules between collab/docs and cli/docs

> - **Note:** 2026-12-20

- Remove CLI/tool-specific leaks (`context --tree`, `-h`/`--help`, `scenario-grouped`) and internal `README.md` content repetition from `agents/collab/docs.md`, keeping `collab/docs` focused on the interface-agnostic `README.md` vs `AGENTS.md` split, progressive disclosure, and `docs/adr/` convention.
- Consolidate `agents/cli/docs.md` into a single CLI-delta bullet specifying `Quick Installation`, task-oriented scenario-grouped `Quick Start` blocks, and exhaustive `Commands`, `Options`, and `Environment` reference tables matching `-h`/`--help` without repeating the general `README.md` tagline/overview rule.
- Pass the `.github/workflows/ci.yml` catalog validator, `context --list`, and `todo --check`.
- Bump: `PATCH`

---

### ✅ [DONE] L36: Clarify bounded edit step size, natural-seam staging, and compact boundary anchors in core/edit

> - **Note:** 2026-12-17

- Bump: `PATCH`
- Tighten `agents/core/edit.md` (`<= 80` columns per line after `# Description:`, 1-4 imperative `- Topic: ...` bullets, no decorative `**` outside code spans) so models split oversized edits across sequential steps instead of hitting output token truncation:
  - Concrete per-step size budget & natural-seam staging: keep each edit step script compact (roughly `<= 150-200` lines of script/patches per turn, accounting for reasoning token overhead) so a single response never risks mid-block output truncation. When a task modifies multiple modules, adds substantial unit tests, or updates documentation alongside large code changes, split the edits across sequential steps along natural seams (for example, target source module(s) + fast syntax/targeted check first, then remaining modules, unit tests, and documentation sync + full project verification + working status and full diff in the final edit step).
  - Compact boundary anchors instead of verbatim `old` + `new` block dumps: forbid pasting multi-hundred-line existing functions or sections verbatim into `old` alongside `new` (which doubles output token usage on a single replacement); instead apply small targeted sub-hunk replacements or slice between short, verified-unique start and end boundary anchors in memory before writing to disk.
- Acceptance criteria:
  - `agents/core/edit.md` defines an explicit per-step script size guideline (`<= ~150-200` lines), natural-seam multi-step staging (`src` vs `tests`/docs with fast intermediate checks and full final verification + diff), and short unique boundary-anchor slicing instead of large verbatim `old` + `new` duplicates.
  - Every line in `agents/core/edit.md` after `# Description:` is `<= 80` columns with zero decorative `**` outside code spans, and the catalog validation script in `.github/workflows/ci.yml` passes cleanly.

---

### ✅ [DONE] L35: Adopt bounded review diff preloading in adapters/todo-md and codify .gitattributes -diff for single-file builds

> - **Note:** 2026-12-16, bounded review diff preloading, .gitattributes -diff rule, and CI cmd(...) validator

- Bump: `MINOR`
- Update `agents/adapters/todo-md.bundle`, `agents/release/single-file-build.md`, `.github/workflows/ci.yml`, and `README.md` to bound preloaded review diffs, suppress empty working-tree diff fragments, and codify `.gitattributes` `-diff` for generated single-file executables:
  - Configurable & bounded review diff preloading (`agents/adapters/todo-md.bundle`, `README.md`):
    - Declare `let review_diff=auto` (`auto | stat | full | none`) and `let review_max_tokens=16000` at the top of `agents/adapters/todo-md.bundle`.
    - Under `if role=review`:
      - When `if review_diff=full`, rebind `let review_max_tokens=0`.
      - When `if .vcs=git and review_diff!=none`: run `cmd(nonempty=1, max_tokens={{review_max_tokens}}) git diff --stat HEAD` if `review_diff=stat`, else `cmd(nonempty=1, max_tokens={{review_max_tokens}}) git diff HEAD`; and when `if task`: run `cmd(max_tokens={{review_max_tokens}}) git log -n 5 --stat --grep="({{task}})"` if `review_diff=stat`, else `cmd(max_tokens={{review_max_tokens}}) git log -n 5 --stat -p --grep="({{task}})"`.
      - When `if .vcs=cvs and review_diff!=none`: run `cmd(max_tokens={{review_max_tokens}}) cvs -nq update` and, when `if review_diff!=stat`, `cmd(max_tokens={{review_max_tokens}}) cvs diff -u`.
    - Document `review_diff` and `review_max_tokens` alongside `done_target`, `review_mode`, and `vcs_mode` in `README.md`.
  - Single-file build `.gitattributes` rule (`agents/release/single-file-build.md`):
    - Update `agents/release/single-file-build.md` (`<= 80` columns, no decorative `**`) to require marking the generated standalone executable with `<executable> -diff` in `.gitattributes` so `git diff` and `git log -p` do not duplicate modular `src/` patches inside the generated artifact.
  - CI `.bundle` directive validator (`.github/workflows/ci.yml`):
    - Update the `.bundle` validator in `.github/workflows/ci.yml` to accept `cmd(k=v, ...) <shell command>` alongside plain `cmd <shell command>` (validating non-empty `<shell command>` and `k=v` syntax inside `cmd(...)`, and tracking any `{{var}}` placeholders referenced across `.bundle` directives).
- Acceptance criteria:
  - `agents/adapters/todo-md.bundle` supports `review_diff` (`auto`, `stat`, `full`, `none`) and `review_max_tokens` (`16000` default, `0` under `full`), omitting empty `git diff HEAD` output via `nonempty=1`.
  - `agents/release/single-file-build.md` wraps within 80 columns and specifies `<executable> -diff` in `.gitattributes`.
  - The catalog validation script in `.github/workflows/ci.yml` passes cleanly across all rules, bundles, and `AGENTS.md`.

---

### ✅ [DONE] L34: Quote --grep="({{task}})" in agents/adapters/todo-md.bundle review diff preloading

> - **Depends on:** `L24 -> L31`
> - **Note:** 2026-12-15, Quoted --grep="({{task}})" in agents/adapters/todo-md.bundle

- Bump: `PATCH`
- Quote the parenthesized task grep pattern in `agents/adapters/todo-md.bundle` under `if role=review` / `if .vcs=git` / `if task`:
  - Change `cmd git log -n 5 --stat -p --grep=({{task}})` to `cmd git log -n 5 --stat -p --grep="({{task}})"` so `bash -c` does not fail with `syntax error near unexpected token '('` (exit code 2) on unquoted parentheses when preloading task commit diffs in `role=review`.
- Acceptance criteria:
  - `agents/adapters/todo-md.bundle` uses `cmd git log -n 5 --stat -p --grep="({{task}})"` under `if role=review` / `if .vcs=git` / `if task`.
  - Catalog validation in `.github/workflows/ci.yml` passes cleanly.

---

### ✅ [DONE] L33: Include vitalio/context-bundle:bundle directive reference rule in role=law and bootstrap.bundle

> - **Note:** 2026-12-15

- Bump: `MINOR`
- Wire the exported `vitalio/context-bundle:bundle` directive-language reference rule into legislative (`role=law`) and repository-bootstrap sessions across `agents/core.bundle`, `agents/bootstrap/bootstrap.bundle`, `agents/role/law.md`, `AGENTS.md`, and `README.md`:
  - **`agents/core.bundle`**:
    - Load `rule vitalio/context-bundle:bundle` when `role=law` (inside an `if role=law` guard in the role-conditional Layer 2 section of `agents/core.bundle`) so every `role=law` session automatically receives the complete `.context.bundle` and `.bundle` directive syntax (`let <k>=$(<cmd>)`, `file $(<cmd>)`, `workdir`, `mount`, `header`, `if`/`elif`/`else`, `.var` builtins, and `--trust`) with zero token overhead in `work`, `review`, `plan`, or `design` sessions.
  - **`agents/bootstrap/bootstrap.bundle`**:
    - Load `rule vitalio/context-bundle:bundle` in `agents/bootstrap/bootstrap.bundle` so greenfield and existing-repository bootstrap sessions (`role=design` with `bootstrap`) have the full `.context.bundle` directive reference when scaffolding `.context.bundle`.
  - **`agents/role/law.md` & docs (`AGENTS.md`, `README.md`)**:
    - Keep `agents/role/law.md` focused on legislative rigor, core-first taxonomy, iterative crystallization audits, and project tailoring conventions without duplicating the directive-level grammar provided by `vitalio/context-bundle:bundle`.
    - Update `README.md` and `AGENTS.md` to reflect that `core.bundle` (`if role=law`) and `bootstrap.bundle` include `vitalio/context-bundle:bundle`.
- Acceptance criteria:
  - `agents/core.bundle` includes `rule vitalio/context-bundle:bundle` under `if role=law`, and `agents/bootstrap/bootstrap.bundle` includes `rule vitalio/context-bundle:bundle`.
  - All `.md` and `.bundle` files under `agents/` and `AGENTS.md` pass the validation checks in `.github/workflows/ci.yml` (`<= 80` columns for rules, `# Description:` header on line 1, no decorative bold outside code, valid `.bundle` directives and conditions).

---

### ✅ [DONE] L32: Require committing and pushing modified child-repository backlog files and auditing workspace status in orchestrator sessions

> - **Note:** 2026-12-15

- Bump: `PATCH`
- Update `agents/collab/multi-repo.md` (included by `agents/orchestrator.bundle`) and `agents/adapters/todo-md/backlog.md` so orchestrator sessions never leave uncommitted or unpushed backlog changes in child repositories:
  - **`agents/collab/multi-repo.md`**:
    - Require that whenever an orchestrator session records or updates tasks in child repository backlogs (`TODO.md` / `TODO_ARCHIVE.md`), it must commit (and push when a remote is configured) those backlog file changes in each modified child repository before committing the orchestrator repository's own backlog, and verify clean work-tree status across all orchestrated repositories before ending the session.
  - **`agents/adapters/todo-md/backlog.md`**:
    - In `` `plan`/`design`/`law` backlog closure ``, expand `in-repo TODO.md / TODO_ARCHIVE.md updates` to cover committing and pushing both in-repo `TODO.md` / `TODO_ARCHIVE.md` updates and any child-repository `TODO.md` / `TODO_ARCHIVE.md` updates made during an orchestrator `plan` or `design` session.

---

### ✅ [DONE] L31: Migrate agents/*.bundle if/elif conditions to canonical |, and/or, and unary key/!key syntax

> - **Note:** 2026-12-14, Migrated agents/*.bundle conditions, rule/doc references, and CI validator to canonical |, and/or, and unary key/!key syntax, and tightened pre-commit crystallization gate in role/law

- Bump: `PATCH`
- Migrate all `.bundle` files and documentation in `agents-rules` from legacy comma-separated `key=a,b`, space-separated implicit `AND`, and trailing `key=` / `key!=` conditions to canonical `|` value alternatives, explicit `and` / `or` operators, and unary `<key>` / `!<key>` predicates:
  - `agents/core.bundle`:
    - `if .os=linux,macos` -> `if .os=linux|macos`
    - `if role!=` -> `if role`
    - `if role=work,design,review code=1` -> `if role=work|design|review and code=1`
    - `if role=work,review code=1` -> `if role=work|review and code=1`
    - `if role=work,law` -> `if role=work|law`
  - `agents/adapters/todo-md.bundle`:
    - `if todo_md.dir!= todo_md.dir!={{.workdir}}` -> `if todo_md.dir and todo_md.dir!={{.workdir}}`
    - `if todo_md.role!=` -> `if todo_md.role`
    - `else if todo_md.status=WIP,NEXT` -> `else if todo_md.status=WIP|NEXT`
    - `else if todo_md.status=NEW,QUESTION,HOLD` -> `else if todo_md.status=NEW|QUESTION|HOLD`
    - `else if .piped=1` -> `else if .piped`
    - `if todo_md.task!=` -> `if todo_md.task`
    - `if todo_md.title!=` -> `if todo_md.title`
    - `if vcs_mode=` -> `if !vcs_mode` (in both `role=work` and `role=review` blocks)
    - `if role=plan,design,review,law` -> `if role=plan|design|review|law`
    - `if task!=` -> `if task`
  - `agents/adapters/todo-md-lite.bundle`:
    - `if todo_md.dir!= todo_md.dir!={{.workdir}}` -> `if todo_md.dir and todo_md.dir!={{.workdir}}`
    - `if todo_md.role!=` -> `if todo_md.role`
    - `if todo_md.task!=` -> `if todo_md.task`
    - `if todo_md.title!=` -> `if todo_md.title`
    - `if vcs_mode=` -> `if !vcs_mode`
    - `if role=plan,design,review,law` -> `if role=plan|design|review|law`
  - `agents/lang/python/python.bundle`:
    - `if role=work,review` -> `if role=work|review`
    - `if role=work,design,review stdlib_only=1` -> `if role=work|design|review and stdlib_only=1`
  - `agents/cli/cli.bundle`:
    - `if role=work,review` -> `if role=work|review`
    - `if role=work,design,review` -> `if role=work|design|review`
  - `agents/release/release.bundle`:
    - `if role=work,review single_file_build=1` -> `if role=work|review and single_file_build=1`
  - Sync `README.md` and `AGENTS.md` examples with the canonical `|`, `and`/`or`, and unary `<key>`/`!<key>` syntax, and verify all bundles with `context --list` and `context -b ...`.

---

### ✅ [DONE] L30: Clarify bootstrap rules for existing repositories, dynamic .context.bundle assembly, and AGENTS.md boundaries

> - **Note:** 2026-12-14, Follow-up from work-tunnel bootstrap review

- Update agents/bootstrap/questionnaire.md and agents/bootstrap/scaffold.md to cover both greenfield repositories and initializing context-bundle in an existing repository.
- Explicitly require dynamic composition in .context.bundle (referencing vitalio/agents-rules bundles/rules) rather than running context --compile into AGENTS.md by default.
- Clarify that AGENTS.md (or local agents/*.md rules) must contain only concise project-specific rules and constraints, never compiled package dumps, and ask the user how to structure rules/bundles before scaffolding.
- Acceptance criteria: agents/bootstrap/ rules clearly distinguish dynamic .context.bundle assembly from --compile and define existing-repo initialization.

---

### ✅ [DONE] L29: Document intermediate WIP progress persistence in adapters/todo-md/work

> - **Note:** 2026-12-06, Tighten child task isolation, artifact locale, and WIP persistence

- Bump: `PATCH`
- Update `agents/adapters/todo-md/work.md` (included by both `adapters/todo-md` and `adapters/todo-md-lite`) to cover saving intermediate progress when a session ends before a multi-step `WIP` task is ready to close:
  - When pausing or finishing a session while the active task remains in progress, record intermediate progress on the `WIP` task via `{{cmd:todo}} --status <ID> WIP -m "<progress>"` (and update the task body via `{{cmd:todo}} --edit <ID> -b ...` or `{{cmd:todo}} --append <ID> -b ...` after reading `{{cmd:todo}} <ID>` when task details changed) instead of calling `{{cmd:todo}} --done <ID>`.
  - Keep the rule agnostic to project-specific task body formatting (checklists, bullets, or prose).
- Acceptance criteria:
  - `agents/adapters/todo-md/work.md` remains concise (`<= 80` columns, no decorative `**`) and passes `.github/workflows/ci.yml` catalog verification checks.

---

### ✅ [DONE] L28: Require English in tests, fixtures, and examples in core/locale

> - **Note:** 2026-12-06, Tighten child task isolation, artifact locale, and WIP persistence

- Bump: `PATCH`
- Tighten `agents/core/locale.md` (`Language & date locale`) so the `{{lang:English}}` rule explicitly covers tests, test fixtures, sample inputs/headers, and task or documentation examples alongside code, comments, output strings, project files, docs, and commit messages:
  - Explicitly forbid non-English prose, quotes, and non-English language tags or sample headers in repository files, translating any quoted user examples before writing them to disk.
  - Note that multi-byte UTF-8 or wide-character tests should use short neutral Unicode tokens (for example `café` or `日本語`) rather than chat-language text.
- Acceptance criteria:
  - `agents/core/locale.md` remains concise (`<= 80` columns, no decorative `**`, no language/tool specifics) and passes the `.github/workflows/ci.yml` catalog verification checks.

---

### ✅ [DONE] L26: Forbid cross-repository ADR and task references in child repository task bodies

> - **Note:** 2026-12-06, Tighten child task isolation, artifact locale, and WIP persistence

- Bump: `PATCH`
- Tighten self-contained child task body and ADR reference boundaries in `agents/collab/multi-repo.md` and `agents/collab/docs.md`:
  - In `agents/collab/multi-repo.md` (`Owning-repository backlog, ADR & mutation boundary`), explicitly require child repository task bodies to remain 100% self-contained within the child repository's `Workdir`: inline all required contract details directly into the child task specification and never reference orchestrator or sibling repository names, paths, tasks, or `docs/adr/*.md` files inside a child repository's `TODO.md` prose (keeping cross-repository ADR references exclusively in the orchestrator's `TODO.md`).
  - In `agents/collab/docs.md` (`Architecture Decision Records (docs/adr/)`), clarify that downstream tasks reference relevant `docs/adr/*.md` paths within the same repository (`in downstream tasks of the same repository`).
- Verify `AGENTS.md` and rule formatting (`<= 80` columns).

---

### ✅ [DONE] L27: Decouple code-heavy core rules and split lightweight todo-md bricks for non-code repositories

> - **Note:** 2026-12-05, Add code=0 gate in core.bundle and lightweight adapters/todo-md-lite bundle

- Problem:
  - `core.bundle` unconditionally loads software-engineering rules (`core/architecture.md` for 300-800 line modules and `core/testing.md` for mirrored unit-test suites) under `role=work,design,review`, adding noise for infrastructure, ops, and documentation repositories.
  - `adapters/todo-md.bundle` assumes a multi-role `plan -> work -> review -> release` lifecycle: setting `done_target=DONE` under `role=work` forces `vcs_mode=push` (requiring manual overrides for local-only git repos), while forcing `todo_md.role=work` hides `adapters/todo-md/backlog.md` so the worker lacks backlog promotion/hygiene rules and repeatedly shells out to `todo -h`.
- Legislative options for `role=law` evaluation:
  - Core software-engineering gating: compare gating `core/architecture.md` and `core/testing.md` behind a boolean `let code=1` default (disabled via `let code=0`) versus extracting a flat `engineering` (or `code`) bundle, while keeping `core/edit.md` and `core/diff-review.md` active for all repositories.
  - Single-role `todo-md` adapter brick: evaluate introducing a flat `adapters/todo-md-lite.bundle` (defaulting to `role=work`, `done_target=DONE`, `vcs_mode=commit`, loading `vitalio/todo-md`, `adapters/todo-md/work`, `work-commit`/`work-tree`, and a lightweight backlog hygiene brick without `REVIEW` or release tagging) versus parameterizing `adapters/todo-md.bundle` without over-engineering.
  - Document the lightweight non-code / single-role recipe in `README.md` and verify `.github/workflows/ci.yml` catalog checks pass.

---

### ✅ [DONE] L25: Crystallize AGENTS.md delta and align design/release rule boundaries

> - **Note:** 2026-11-30, crystallized AGENTS.md delta and aligned design/release rule boundaries

- Remove duplicated `role/law.md` and `README.md` instructions from `AGENTS.md`.
- Separate `role=law` release-bumping closure from `role=design`/`role=plan` backlog commits in `agents/adapters/todo-md/backlog.md`.
- Expose `agents/lang/python/stdlib.md` to `role=design` in `agents/lang/python/python.bundle`.
- Replace Python-specific `os.replace` with language-agnostic `atomic rename` in `agents/cli/lifecycle.md`.
- Align single-file artifact rebuild allowance on dynamic `VERSION` bumps across `agents/core/diff-review.md` and `agents/adapters/todo-md/work-push.md`. (PATCH)

---

### ✅ [DONE] L24: Implement configurable work/review handoff bricks (done_target, review_mode, vcs_mode), review diff preloading, and project drift audit rules

> - **Depends on:** `L23`
> - **Note:** 2026-11-30, Implemented configurable work/review handoff bricks, review diff preloading, core/isolation reasoning boundary, core/external promotion, and catalog crystallization

- Bump: `MINOR`
- Implement the configurable 3-parameter `work`/`review` handoff constructor (`done_target`, `review_mode`, `vcs_mode`), modular atomic rule bricks under `agents/adapters/todo-md/`, declarative `sN/0` review diff preloading, and dual-scope task/project drift audit rules per `todo-flow` ADR 0007:
  - **Three-parameter routing & `sN/0` review diff preloading in `agents/adapters/todo-md.bundle`**:
    - Declare `let done_target=REVIEW`, `let review_mode=auto`, and `let vcs_mode=commit` at the top of `agents/adapters/todo-md.bundle` (after `let cmd={todo_md.cmd:todo}` and external `todo_md.dir` rebinding from `L23`).
    - Under `if role=work`, compute role-aware `vcs_mode` defaults (preserved when overridden by caller/CLI `inherited_vars` per `context-bundle:F46`): `if .vcs=cvs -> let vcs_mode=tree`, `else if done_target=DONE -> let vcs_mode=push`, `else -> let vcs_mode=commit`; load `rule adapters/todo-md/work` and branch on `vcs_mode` to load `rule adapters/todo-md/work-tree`, `rule adapters/todo-md/work-commit`, or `rule adapters/todo-md/work-push`.
    - Under `if role=plan,design,review,law`, load `rule adapters/todo-md/backlog`.
    - Under `if role=review`, compute role-aware `vcs_mode` defaults (`if .vcs=cvs -> let vcs_mode=commit`, `else -> let vcs_mode=push`), branch on `review_mode` to load `rule adapters/todo-md/review-auto` (`if review_mode=auto`) or `rule adapters/todo-md/review-confirm` (`else if review_mode=confirm`), and branch on `vcs_mode` to load `rule adapters/todo-md/review-commit` (`if vcs_mode=commit`) or `rule adapters/todo-md/review-push` (`else if vcs_mode=push`; loading neither when `vcs_mode=tree`).
    - Under `if role=review`, preload task and worktree diffs into `sN/0`: for `if .vcs=git`, run `cmd git diff HEAD` and `if task!= -> cmd git log -n 5 --stat -p --grep=({task:})`; for `if .vcs=cvs`, run `cmd cvs -nq update` and `cmd cvs diff -u`.
  - **Atomic handoff & review rule bricks (`agents/adapters/todo-md/*.md`)**:
    - `agents/adapters/todo-md/work.md`: start active task with `{cmd:todo} --status <ID> WIP` on step 1; when the task card contains a `- Review (... — changes requested):` section (or existing in-scope commit/worktree state for `<ID>`), preserve the `Delivered & verified` work and execute the `To fix` remediation checklist; record out-of-scope findings as `NEW` via `{cmd:todo} --add <PREFIX> "<title>" -b "<problem and impact>"`.
    - `agents/adapters/todo-md/work-tree.md`: after verification and diff audit pass, run `{cmd:todo} --done <ID> -m "<summary>"` (or `--done --archive <ID>` if `{done_target:REVIEW}` is `DONE`) and leave deliverable changes uncommitted in the working tree without running VCS commit, tag, or push commands.
    - `agents/adapters/todo-md/work-commit.md`: in the final guarded commit step, run `{cmd:todo} --done <ID> -m "<summary>"` (transitioning to `🔎 [REVIEW]`) and record a local VCS commit (`<Summary> (<ID>)`, staging `TODO.md` only when it resides inside `Workdir`) without bumping `VERSION`, creating a release tag, or pushing to remote.
    - `agents/adapters/todo-md/work-push.md`: in the final guarded commit step, run `{cmd:todo} --done --archive <ID> -m "<summary>"` (or `{cmd:todo} --done <ID> -m "<summary>"` when `{done_target:REVIEW}` is `REVIEW`), commit deliverables (bumping `VERSION` and tagging `vX.Y.Z` when `release` rules apply and the task transitions to `DONE`), and push to remote.
    - `agents/adapters/todo-md/review-auto.md` & `agents/adapters/todo-md/review-confirm.md`:
      - When reviewing a task (`task!=`): claim active review on step 1 (`{cmd:todo} --status <ID> REVIEW -m "reviewing: <existing_note>"` batched with verification checks). On **Pass** (all in-scope Stage 1 and Stage 2 criteria satisfied), archive via `{cmd:todo} --done <ID> -m "<review summary>"` (and record any out-of-scope findings as `NEW` via `{cmd:todo} --add`). On **Fail** (in-scope defects or missing acceptance criteria), never archive as `DONE` or spawn separate bug tickets; return the same task `<ID>` to `🎯 [NEXT]` via `{cmd:todo} --promote <ID> -m "changes requested: <reason>"` and `{cmd:todo} --append <ID> -b ...` recording `- Review (<short_sha or uncommitted worktree> — changes requested):` with `Delivered & verified:` (what is already implemented in `<short_sha>` or the working tree and must be preserved) and `To fix:` (numbered remediation checklist with backticked file paths, symbols, evidence, and acceptance criteria).
      - When auditing a project, subsystem, or rules without a target task (`task=`): record discovered defects, cross-component drift, or rule mismatches in `TODO.md` via `{cmd:todo} --add <B|L|D|F> "<title>" -b "<problem, evidence, and impact>"`.
      - In `review-auto.md`, execute the `{cmd:todo}` mutations immediately upon completing the two-stage audit without stopping to ask the user; in `review-confirm.md`, present the audit report and proposed `{cmd:todo}` actions in chat first and execute them once the user confirms.
    - `agents/adapters/todo-md/review-commit.md` & `agents/adapters/todo-md/review-push.md`: define VCS authority after `role=review` updates `TODO*.md` (`review-commit.md` commits verified working-tree deliverables and in-repo `TODO*.md` without pushing to remote; `review-push.md` commits verified deliverables and in-repo `TODO*.md`, dynamically bumps `VERSION` + rebuilds single-file artifacts + tags `vX.Y.Z` when `release` rules are active on a `PASS` transition to `DONE`, and pushes to remote).
    - `agents/adapters/todo-md/backlog.md`: keep prefix routing (`F`/`B -> work`, `D -> design`, `L -> law`), `NEW` vs `NEXT` readiness promotion, `{cmd:todo} --check`, and `D*`/`L*` closure concise without duplicating the `review-*.md` bricks or upstream `vitalio/todo-md` CLI flag reference.
  - **Core role, start, VCS, and SemVer rule alignment (`agents/role/review.md`, `agents/core/start.md`, `agents/vcs/git.md`, `agents/release/semver.md`)**:
    - In `agents/role/review.md` (keeping it 100% tool-agnostic without `todo` references), explicitly cover both task-deliverable review and holistic project/subsystem/rule drift auditing (verifying consistency across code, tests, user/agent documentation, and declared rules/bundles).
    - In `agents/core/start.md`, specify that uncommitted working-tree changes belonging to the active session task (such as uncommitted deliverables under review or rework) are expected in-scope state and must be audited or continued directly without stopping to ask the user.
    - In `agents/vcs/git.md` and `agents/release/semver.md`, scope `VERSION` bumps, `vX.Y.Z` release tagging, and `git push` to release/publish steps rather than forcing a release bump and push on local pre-review commits.
  - **Reasoning & output boundary (`agents/core/isolation.md`), `core/external.md` promotion, and cross-layer catalog deduplication (`agents/role/work.md`, `agents/role/design.md`, `agents/lang/python/unittest.md`)**:
    - Move `agents/collab/external.md` to `agents/core/external.md` and update `agents/core.bundle` (`rule core/external`), `AGENTS.md`, and `README.md` so `agents/core.bundle` never reaches into `agents/collab/` and `agents/collab/` remains strictly for opt-in collaboration conventions (`commits.md`, `docs.md`, `multi-repo.md`).
    - In `agents/core/isolation.md`, add a universal `Reasoning & output boundary` bullet instructing the agent to keep internal reasoning, hypothesis deliberation, and drafting strictly inside the thinking channel, never emit fenced code drafts or mentally simulate execution inside thinking, never leak self-talk or duplicated chain-of-thought into the visible response, and emit concise, direct output across all roles and interfaces.
    - In `agents/role/work.md`, keep only the `role=work` delta in `Direct execution` (act immediately on step 1 for an agreed task without restating the plan, limiting pre-step prose to at most one concrete sentence and writing code/scripts only once directly inside the execution block) without duplicating the universal thinking/output boundary from `agents/core/isolation.md`.
    - In `agents/role/design.md`, replace hardcoded `F*` and `TODO.md` references with tool-agnostic project backlog wording so `agents/role/` remains 100% decoupled from `todo-md` prefix conventions.
    - In `agents/lang/python/unittest.md`, remove the duplicated large-buffer substring assertion sentence (`self.assertEqual(src.count(needle), 1)` / slice) already covered by `agents/core/testing.md`.
  - Verify `.github/workflows/ci.yml` catalog validation passes with zero orphaned rules or undeclared template variables.

---

### ✅ [DONE] L23: Adopt .os/.vcs/.workdir builtins, bind todo -C {todo_md.dir} for external ticket workspaces, and scope external TODO.md commits

> - **Note:** 2026-11-30, Adopted .os/.vcs/.piped/.workdir builtins, bound {todo_md.cmd:todo} -C {todo_md.dir:}, and scoped external TODO.md commits

- Bump: `MINOR`
- Update `agents/core.bundle`, `agents/adapters/todo-md.bundle`, `agents/adapters/todo-md/work.md`, `agents/adapters/todo-md/backlog.md`, `agents/core/plan.md`, `README.md`, and `.github/workflows/ci.yml` per `todo-flow` ADR 0006:
  - **Leading-dot engine builtins in `agents/core.bundle`, `agents/adapters/todo-md.bundle`, and CI validator (`.github/workflows/ci.yml`)**:
    - Update `agents/core.bundle` environment guards (`if .os=linux,macos`, `if .os=linux`, `if .os=macos`, `if .vcs=git`, `if .vcs=cvs`) and `agents/adapters/todo-md.bundle` (`else if .piped=1`) to use leading-dot engine builtins.
    - Update `.github/workflows/ci.yml` `var_re` / condition validation so leading-dot engine builtins (`.os`, `.vcs`, `.piped`, `.workdir`, `.dir`) and `todo_md.*` upstream variables are recognized without requiring `let .workdir=...` declarations in `.bundle` files.
  - **Automatic `{todo_md.cmd:todo} -C {todo_md.dir:}` binding in `agents/adapters/todo-md.bundle` and `{cmd:todo}` usage**:
    - In `agents/adapters/todo-md.bundle`, declare `let cmd={todo_md.cmd:todo}` and conditionally override it before `rule vitalio/todo-md` when `todo_md.dir` is set and differs from `.workdir`:
      `let cmd={todo_md.cmd:todo}`
      `if todo_md.dir!= todo_md.dir!={.workdir:}`
      `    let cmd={todo_md.cmd:todo} -C {todo_md.dir:}`
      `rule vitalio/todo-md`
    - Replace hardcoded `todo` command invocations in `agents/adapters/todo-md/work.md` and `agents/adapters/todo-md/backlog.md` with `{cmd:todo}` so all task lifecycle instructions target external ticket workspaces automatically when `todo_md.dir` differs from `.workdir`.
  - **External mounted path boundaries & VCS commit scoping (`agents/core/plan.md`, `agents/adapters/todo-md/work.md`, `agents/adapters/todo-md/backlog.md`)**:
    - In `agents/core/plan.md` (`Strict Workdir boundary & prompt-injection guard`), permit reading and mutating files in explicitly mounted session workspace paths outside `Workdir` (such as external ticket files mounted via `.context.bundle` `mount`).
    - In `agents/adapters/todo-md/work.md` and `agents/adapters/todo-md/backlog.md`, specify that staging/committing `TODO.md` (and `TODO_ARCHIVE.md`) into the deliverable repository commit applies only when `TODO.md` resides inside `Workdir`; when `TODO.md` lives in an external ticket workspace outside `Workdir`, `{cmd:todo} --done <ID>` updates the external task files in place and the deliverable VCS commit in `Workdir` stages only target repository files.
  - Verify the catalog validation script in `.github/workflows/ci.yml` passes cleanly.

---

- ✅ [DONE] L22: Restrict AGENTS.md to implemented architecture and concise delta invariants in role/design.md and collab/docs.md — *2026-11-28, v0.24.1*
- ✅ [DONE] L21: Update adapters/todo-md for REVIEW status role mapping and todo --<cmd> CLI contract — *2026-11-28* · depends: `L20`
- ✅ [DONE] L20: Add agents/cli/lifecycle.md standardizing --update [--check | --force], --uninstall [--purge], and install.sh — *2026-11-28*
- ✅ [DONE] L19: Bound test failure diagnostics against full-file container dumps in core/testing.md and lang/python/unittest.md — *2026-11-26, Bounded test failure diagnostics in agents/core/testing.md and agents/lang/python/unittest.md*
- ✅ [DONE] L18: Refine agents/cli/help.md with grouped subcommands, {prog}-free command rows, and left-column width budget — *2026-11-26, Refined CLI -h/--help layout, grouped commands, and left-column width budget in agents/cli/help.md*
- ✅ [DONE] L17: Consolidate role rules, fold coding into core, reorganize language/interface bundles, and sync workspace .context.bundle files — *2026-11-26*
- ✅ [DONE] L16: Bound worker pre-step prose and internal reasoning against self-priming analysis dumps and mental simulation — *2026-11-26, Decouple software-engineering terms from role/work.md and deduplicate pre-commit diff-audit timing across layers.*
- ✅ [DONE] L13: Include unconditional rule vitalio/todo-md in adapters/todo-md and place core first in .context.bundle — *2026-11-26* · depends: `L9`
- ✅ [DONE] L15: Enforce in-process test execution, fixture caching, and subprocess hygiene across coding, python, and posix rules — *2026-11-25, Enforced in-process test execution, fixture cloning, and subprocess hygiene across coding, python, and posix rules*
- ✅ [DONE] L14: Deduplicate POSIX OS rules, decouple tool leaks, and harden CI bundle validation — *2026-11-25, Deduplicated POSIX OS rules, removed tool leaks, and hardened CI bundle validator*
- ✅ [DONE] L9: Codify ADR ownership boundary between orchestrator and child repositories in agents/collab/multi-repo.md — *2026-11-24*
- ✅ [DONE] L12: Decouple universal role/law.md from agents-rules catalog taxonomy — *2026-11-24*
- ✅ [DONE] L11: Remove context configuration tailoring overlap from role/design.md — *2026-11-24*
- ✅ [DONE] L10: Require explicit file paths on git add/commit and forbid whole-tree staging flags — *2026-11-24*
- ✅ [DONE] L8: Declare chat_lang and chat_date_fmt bundle parameters and enforce let coverage in CI — *2026-11-24*
- ✅ [DONE] L5: Document operating roles and bundle parameters in README.md — *2026-11-24, Documented operating roles and bundle configuration parameters in README.md.* · depends: `L7`
- ✅ [DONE] L7: Make role inheritance explicit in coding/ and remove Python/Git/CLI leaks from core/ and coding/ — *2026-11-24, Explicit role inheritance in coding/ and language/VCS/CLI-agnostic core/ and coding/ rules*
- ✅ [DONE] L6: Refine adapters/todo-md and collab/multi-repo for post-add ID wiring and orchestrator boundaries — *2026-11-23, Codified NEW vs NEXT status contract, post-add -q ID wiring, two-phase child-repo discovery and orchestrator boundaries, and worker pre-commit self-audit.*
- ✅ [DONE] L2: Update adapters and documentation for renamed CLIs (todo, context, run) — *2026-11-23, Renamed adapters/todo-md and updated CLI references to todo, context, and run.*
- ✅ [DONE] L4: Require substantive completion summary in core/end.md and role/work.md — *2026-11-23, Updated agents/core/end.md and agents/role/work.md to require a substantive completion summary.*
- ✅ [DONE] L3: Define README.md progressive-disclosure and CLI reference formatting rules — *2026-11-23, split stack/cli into cli.bundle/help.md/docs.md, added README progressive-disclosure and cross-section help alignment rules, declared explicit bundle let defaults, and expanded role=law*
- ✅ [DONE] L1: Audit and slim all rules, add role=law and adapters/todo_md, drop Windows support, and migrate to agents/ — *2026-11-23, Migrated taxonomy to agents/, added role=law, coding/, stack/python/, adapters/todo_md, release/github-ci, bootstrap, and ci.yml* · depends: `D1`, `F42`
- ❌ [CANCELED] F40: Add concise release/github-ci rule and tag-triggered GitHub Release workflow — *Consolidated into L1*
- ❌ [CANCELED] F20: Audit and slim all rules, add role=law and adapters/todo_md, drop Windows support, and migrate to agents/ — *Consolidated into L1 per ADR 0003* · depends: `D1`, `F40`, `F42`, `F43`, `F44`
- ❌ [CANCELED] F44: Simplify role/plan.md Target files rule to record only already-known files without dedicated search steps or slices — *Consolidated into L1 per ADR 0003*
- ❌ [CANCELED] F43: Clarify in rules/stack/cli.md that --help 100-column width is measured in display columns rather than mawk UTF-8 bytes — *Consolidated into L1 per ADR 0003*
- ❌ [CANCELED] F25: Rename project and package references from agents-rules to ctx-taxonomy — *vitalio/agents-rules keeps its repository and package name per todo_flow:D1/D8 (docs/adr/0003-task-targeted-bundle-architecture-and-atomic-rule-taxonomy.md)*
- ✅ [DONE] F42: Add opt-in collab/commits rule and remove other-task TODO.md cleanup from role=work diff review — *2026-11-22*
- ✅ [DONE] F41: Require explicit '- Target files:' bullet and drift-proof symbol slices in role/plan.md — *2026-11-22*
- ❌ [CANCELED] F39: agents_bundle include silently ignores glob patterns — *Tracked in agents_bundle:F29 (glob include implementation) and agents-rules:F20 (.agents_bundle migration to include agents/\*\*/AGENTS.md)*
- ✅ [DONE] F5: Wrap prose at ~80 columns across all remaining rule files — *2026-11-21* · depends: `F31`, `F32`, `F34`
- ✅ [DONE] F32: Add session isolation rule, forbid AI trailers, refine plan/work role protocols, and preload AGENTS.md via include globs — *2026-11-21, Added session isolation and AI attribution rules, refined plan/work/design/review roles, expanded code structure axioms, and preloaded scoped AGENTS.md files*
- ✅ [DONE] D1: Design composable role extensions and domain overlays — *2026-11-21, Designed composable role overlays (agents/coding/\*) and orthogonal agents/stack/python/\* subtree* · depends: `F16`, `F9`
- ❌ [CANCELED] F36: Clarify worker task-closing step and out-of-scope backlog recording in rules/role/work.md — *Consolidated into F32*
- ❌ [CANCELED] F35: Preload root AGENTS.md and scoped rules/**/AGENTS.md via include in .agents_bundle — *Consolidated into F32*
- ❌ [CANCELED] F33: Specify planner line-range preloading (path:start-end) on NEXT promotion and atomic planning session boundary in rules/role/plan.md — *Consolidated into F32*
- ❌ [CANCELED] F38: Worker has no guidance on how to record a new backlog item — *Consolidated into F36*
- ❌ [CANCELED] F37: Worker-recorded backlog items have no defined commit path when no code commit follows — *Consolidated into F36*
- ✅ [DONE] F31: Specify --help column alignment, {prog} placeholder accounting, and <=100-col width in rules/stack/cli.md — *2026-11-21*
- ✅ [DONE] F34: Enforce brief between-step worker prose, in-step test runs, and domain-named test methods — *2026-11-21*
- ✅ [DONE] F13: Define role handoff contracts, target-file closure, and preloaded-context execution in rules/role/ — *2026-11-20, Defined role handoff contracts, target-file closure, and preloaded-context execution across rules/role/* · depends: `F9`, `F16`
- ✅ [DONE] F4: Support greenfield project bootstrap and tool-agnostic wording in role/design — *2026-11-20*
- ✅ [DONE] F30: Require modular test files in tests/ and shared fixtures in tests/helpers.py — *2026-11-20*
- ✅ [DONE] F29: Sync with origin before starting work and push release tags atomically — *2026-11-20, Updated rules/vcs/git.md and rules/release/semver.md to require upstream git sync before work/backlog mutations and atomic release tag pushes*
- ✅ [DONE] F28: Preserve live dot-progress test output and forbid piping test runners through tail/head/grep — *2026-11-19, Updated rules/core/edit.md, rules/core/diff-review.md, and rules/stack/python-cli.md to preserve live dot-progress test output and forbid piping test runners through tail, head, or grep*
- ✅ [DONE] F23: Add portable multi-repository coordination rule and orchestrator bundle preset — *2026-11-20*
- ✅ [DONE] F24: Remove bundle vitalio/run_block from .agents_bundle and README.md — *2026-11-19*
- ✅ [DONE] F9: Rename role/execute to role/work — *2026-11-19*
- ✅ [DONE] F16: Rename role/audit to role/review with two-stage quality gate — *2026-11-19*
- ✅ [DONE] F27: Clarify SemVer planning rules and version notation in rules/release/semver.md — *2026-11-19*
- ✅ [DONE] F26: Add bounded edit-stage rule to avoid oversized output blocks — *2026-11-19, Added bounded edit-stage rule to core/edit and multi-stage diff clarification to core/diff-review*
- ✅ [DONE] F18: Define responsibility split between README.md and AGENTS.md in core/docs — *2026-11-19*
- ✅ [DONE] F19: Extract internal task ID restriction from collab/external into a separate opt-in rule — *2026-11-19, Extracted internal task ID restriction to collab/no-task-ids and released v0.12.0*
- ✅ [DONE] F6: Group bundle directives at the top of .agents_bundle — *2026-11-19*
- ✅ [DONE] F12: Define pre-release versioning convention in release/semver — *2026-11-19, Added PRE-RELEASE clause to rules/release/semver.md and bumped VERSION to 0.11.1*
- ✅ [DONE] F22: Split python-cli into a base rule and opt-in Python extension rules — *2026-11-16*
- ❌ [CANCELED] F11: Remove leftover .bundle authoring references from AGENTS.md — *Superseded by F20: rulesets are being replaced by .bundle files*
- ✅ [DONE] F10: Specify structured --help layout and complete option listings in stack/cli — *2026-11-16*
- ✅ [DONE] F21: Remove redundant test start-indicator requirement from core and stack rules — *2026-11-16*
- ✅ [DONE] F17: Use default unittest verbosity 1 for dot progress instead of -q — *2026-11-16, Updated Concise unittest execution in rules/stack/python-cli.md*
- ❌ [CANCELED] F7: Verify completed task specification compliance in role/audit — *Superseded by F16: renamed role/audit to role/review with two-stage verification*
- ✅ [DONE] F15: Add unit test output hygiene and failure diagnostics rules in stack/python-cli — *2026-11-15, Added unit test output hygiene, failure diagnostics, and filesystem isolation rules to rules/stack/python-cli.md*
- ✅ [DONE] F14: Standardize concise test runner output with start indicator and full failure details — *2026-11-15, Standardized concise test-runner output rules across core/edit, core/diff-review, and stack/python-cli*
- ✅ [DONE] F1: Bootstrap .agents_bundle and TODO.md and refine semver/todo_md release rules — *2026-11-14*
- ✅ [DONE] F2: Move tool bundles to tool repositories and remove --agents from stack/cli rule — *2026-11-14*
- ✅ [DONE] F3: Align core/plan and role/execute for pre-agreed backlog tasks — *2026-11-14, Aligned core/plan, role/execute, and core/start for pre-agreed backlog tasks*
- ✅ [DONE] F8: Scope file reads and recursive searches to target directories in core/plan — *2026-11-15, Scoped file reads and recursive searches to target directories in core/plan*
