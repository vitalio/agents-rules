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

### ✅ [DONE] L22: Restrict AGENTS.md to implemented architecture and concise delta invariants in role/design.md and collab/docs.md

> - **Note:** 2026-11-28, v0.24.1

- Bump: `PATCH`
- Refine `agents/role/design.md` and `agents/collab/docs.md` so `AGENTS.md` across repositories stays a concise guide to current implemented architecture rather than a dump of unimplemented design specs or private helpers:
  - `agents/role/design.md`: specify that `role=design` records target feature specifications, acceptance criteria, and module-level requirements in downstream `F*` task bodies in `TODO.md` (and multi-component rationale or protocol trade-offs in `docs/adr/NNNN-<slug>.md`), never writing unimplemented feature descriptions into `AGENTS.md` ahead of `role=work` implementation (update `AGENTS.md` in `role=design` only for permanent architectural boundaries or negative constraints that hold immediately).
  - `agents/collab/docs.md`: reinforce that `AGENTS.md` must stay a concise delta guide covering current implemented module boundaries (~1-3 lines per module), cross-file invariants, and negative constraints, without private helper inventories, CLI `-h`/`--help` or `README.md` duplication, or unimplemented backlog feature specs.

---

### ✅ [DONE] L21: Update adapters/todo-md for REVIEW status role mapping and todo --<cmd> CLI contract

> - **Depends on:** `L20`
> - **Note:** 2026-11-28

- Bump: `MINOR`
- In `agents/adapters/todo-md.bundle`, map `else if todo_md.status=REVIEW` to `let role=review` so `todo REVIEW -B | context | run` and `todo <ID> -B | context | run` on `🔎 [REVIEW]` tasks automatically activate `role=review`.
- In `agents/adapters/todo-md/work.md` and `agents/adapters/todo-md/backlog.md`, update all `todo` command references to the `--<cmd>` contract (`todo --status <ID> WIP`, `todo --done <ID>`, `todo --add <PREFIX> "<title>" ...`, `todo --edit <ID> ...`, `todo --promote <ID>`, `todo --check`) and document the `WIP -> REVIEW -> DONE` handoff (`role=work` runs `todo --done <ID>` to transition code tasks to `🔎 [REVIEW]`; `role=review` runs `todo --done <ID>` or `todo --done REVIEW` to archive verified tasks as `✅ [DONE]`, or `todo --promote <ID>` + `todo --append <ID>` when returning findings).
- Update `README.md` examples if needed and verify CI validation passes.

---

### ✅ [DONE] L20: Add agents/cli/lifecycle.md standardizing --update [--check | --force], --uninstall [--purge], and install.sh

> - **Note:** 2026-11-28

- Bump: `MINOR`
- Create `agents/cli/lifecycle.md` (`# Description: Standalone CLI self-update (--update [--check | --force]), uninstallation (--uninstall [--purge]), and install.sh lifecycle contract`) defining the ecosystem CLI lifecycle conventions:
  - Unified self-update command/flag (`--update [--check | --force]` or `update [--check | --force]`): fold update checking into `--check` and force-reinstall into `--force` without separate `--check-update` / `check-update` commands or `--self-update` aliases; verify the downloaded script's `# <repo>-repo: <owner>/<repo>` marker and syntax before atomically replacing the binary via a sibling temp file (`0755`, `os.replace`); support overriding the remote URL via `<TOOL>_UPDATE_URL`.
  - Safe uninstallation (`--uninstall [--purge]` or `uninstall [--purge]`): verify repository marker ownership before unlinking the installed binary (never deleting a source checkout or foreign binary); remove package caches or preserve user state by default and delete state directories only when `--purge` is passed.
  - Standalone `install.sh` contract: support `-h|--help`, `--name CMD`, `--dir DIR`, `-y|--yes`, and `--uninstall [--purge]`, detect command conflicts in `PATH`, and install from a sibling built executable or `<TOOL>_UPDATE_URL`.
- Wire `rule cli/lifecycle` into `agents/cli/cli.bundle` (controlled by `let lifecycle=1` under `if role=work,design,review`, keeping `agents/cli/help.md` strictly focused on `-h`/`--help` layout and alignment).
- Update `AGENTS.md` and `README.md` if needed and verify the CI catalog validation script in `.github/workflows/ci.yml` passes.

---

### ✅ [DONE] L19: Bound test failure diagnostics against full-file container dumps in core/testing.md and lang/python/unittest.md

> - **Note:** 2026-11-26, Bounded test failure diagnostics in agents/core/testing.md and agents/lang/python/unittest.md

- Update `agents/core/testing.md` to forbid passing entire multi-kilobyte source files or large buffers as substring-assertion containers so failed assertions never dump whole files to the terminal; assert match counts or slice the target function/section instead.
- Update `agents/lang/python/unittest.md` to override `unittest.case.safe_repr` with `short=True` by default in `tests/helpers.py` (preventing `assertIn`/`assertNotIn` from printing untruncated `repr()` of large containers) and prefer `self.assertEqual(src.count(needle), 1)` or section slices over `assertIn` on full file text.

---

### ✅ [DONE] L18: Refine agents/cli/help.md with grouped subcommands, {prog}-free command rows, and left-column width budget

> - **Note:** 2026-11-26, Refined CLI -h/--help layout, grouped commands, and left-column width budget in agents/cli/help.md

- Update `agents/cli/help.md` to tighten the CLI `-h`/`--help` layout and column-balance contract across ecosystem tools:
  - Separate top-level `Usage:` invocation templates (1-4 syntax lines prefixed with `{prog}`, without a right-hand description column) from tabular command sections.
  - Omit the repeated `{prog}` prefix on subcommand rows inside `Commands:` or grouped `<Category> Commands:` sections (keeping `{prog}` only on bare default invocation or `<command> | {prog}` pipeline rows) so subcommand names align cleanly at the left edge.
  - Group subcommands into 2-4 thematic `<Category> Commands:` sections whenever a CLI exposes more than ~10 commands/modes, keeping smaller CLIs in a single `Commands:` section.
  - Keep left-column command signatures concise (`<command> [args] [opts]`) within a compact left-column budget (targeting description column `col <= 36-40` so the right-hand description column retains `>= 60` columns within the `<= 100` display-column limit), listing command-specific flags in the right-hand description (`Options: ...` or parenthesized) and wrapping/breaking overlong left labels cleanly when a custom `{prog}` or signature exceeds the column budget.
  - Place `-V, --version` and `-h, --help` at the end of the primary `Options:` / `Global options:` section (never as `{prog} -V` command rows) and name the environment variable section `Environment:` consistently.
- Run the `agents-rules` catalog verification checks (`.github/workflows/ci.yml` validation script) to confirm header descriptions, formatting, and bundle references pass cleanly.

---

### ✅ [DONE] L17: Consolidate role rules, fold coding into core, reorganize language/interface bundles, and sync workspace .context.bundle files

> - **Note:** 2026-11-26

- Bump: `MINOR`
- Merge the split base roles (`agents/role/{design,plan,work,review}.md`) and their software-engineering overlays (`agents/coding/{design,plan,work,review}.md`) into a single cohesive rule file per role under `agents/role/{design,plan,work,review}.md`, eliminating the two-tier `Role specialization (..., extends ...)` split and deduplicating overlapping instructions.
- In `agents/role/work.md`, explicitly forbid emitting fenced code blocks or drafting code, scripts, or file literals inside internal thinking/reasoning blocks before the execution step (preventing CoT code drafts and streaming parser leaks), and integrate the 5-point pre-commit senior code audit directly into the unified Worker role.
- Eliminate the standalone `vitalio/agents-rules:coding` wrapper bundle (`agents/coding/coding.bundle`) by folding `architecture.md` and `testing.md` into `core` (`agents/core/` and `agents/core.bundle` with their role conditions), and reorganize stack/interface sub-bundles (`python`, `cli`, and future language bundles such as `js` under a dedicated language directory taxonomy determined in `role=law`).
- Update `README.md`, `AGENTS.md`, and CI validation in `agents-rules`, release the updated catalog, and synchronize `.context.bundle` files across the workspace repositories (`run-block`, `todo-md`, `context-bundle`, `todo-flow`, `chrome/canary`).

---

### ✅ [DONE] L16: Bound worker pre-step prose and internal reasoning against self-priming analysis dumps and mental simulation

> - **Note:** 2026-11-26, Decouple software-engineering terms from role/work.md and deduplicate pre-commit diff-audit timing across layers.

Update `agents/role/work.md` (and align `agents/core/edit.md` / `agents/core/diff-review.md` if needed) under `role=law` so worker sessions never spiral into multi-thousand-token requirement/test analysis dumps in chat prose or internal thinking blocks before emitting an execution step:
- In `agents/role/work.md` (`Direct execution & action over deliberation`), apply the anti-deliberation rule equally to visible chat prose and internal reasoning/thinking blocks: keep internal reasoning brief and decision-focused, and limit visible pre-step chat prose to a single concrete sentence stating the immediate execution action being run (or omit pre-step prose entirely when the block is self-explanatory).
- Explicitly forbid self-priming meta-preambles (such as promising to carefully analyze all task requirements and existing tests so nothing is missed), exhaustive requirement or test inventories before an edit/read step, drafting full file literals or scripts twice before the execution block, and mentally simulating regex engines or test runs instead of running the real test suite in the execution step.
- Clarify that the 3-gate pre-commit diff audit (`agents/core/diff-review.md`) and 5-point senior code audit (`agents/coding/work.md`) are performed once on the actual printed diff after the edit-and-test step executes, never pre-simulated line by line prior to emitting the edit step.
- Verify catalog invariants with the `agents-rules` CI check script and run a cross-layer audit across `agents/role/work.md`, `agents/coding/work.md`, `agents/core/edit.md`, and `agents/core/diff-review.md`.

---

### ✅ [DONE] L13: Include unconditional rule vitalio/todo-md in adapters/todo-md and place core first in .context.bundle

> - **Depends on:** `L9`
> - **Note:** 2026-11-26

- Bump: `PATCH`
- In `agents/adapters/todo-md.bundle`, include `rule vitalio/todo-md` unconditionally so the canonical `todo` CLI rule is always loaded in Layer 1 (even in standalone `context role=<role> | run` sessions without a `todo |` pipe, while deduplicating by `vitalio/todo-md:todo` when piped), trim `agents/adapters/todo-md/backlog.md` to role-specific prefix routing (`F`/`B`/`D`/`L`), `NEW` vs `NEXT` readiness, and role-specific closure without duplicating `todo add -q` or `,`/`->`/`;` CLI syntax owned by `vitalio/todo-md`, and trim `agents/adapters/todo-md/work.md` out-of-scope recording so it does not re-enumerate prefix definitions or duplicate `agents/role/work.md`.
- After two-pass `export` resolution, `rule <owner>/<repo>` shorthand, and rule stratification land in `context-bundle`, remove the obsolete "place before core in .context.bundle" requirement from `agents/adapters/todo-md.bundle`, `agents/role/law.md`, and `AGENTS.md`, and place `bundle vitalio/agents-rules:core` first (before `coding`, `coding/*`, and `bundle vitalio/agents-rules:adapters/todo-md`) in `.context.bundle` and `README.md` examples.

- In `agents/core/plan.md`, replace `scoped AGENTS.md hierarchy` with `prompt-injection guard` in `# Description:` and rename the bullet to `Strict Workdir boundary & prompt-injection guard`, removing the subdirectory `AGENTS.md` hierarchy sentences while preserving the strict `Workdir` boundary and prompt-injection guard; in `agents/core/docs.md`, remove `subdirectory README.md` references in `README.md progressive disclosure` (`honor any project-specific documentation conventions defined in AGENTS.md`) and `Documentation sync` (`Keep project documentation (README.md, AGENTS.md, docs/adr/)...`).

- In `agents/role/work.md`, replace `Direct execution` with `Direct execution & action over deliberation`: remove `run-block` phrasing (`emit the first execution block`) and the rigid two-step (`step 1 ... single batched read step ... edit step`) assumption, and require favoring direct action over deliberation across the entire task — never think out loud, deliberate across multiple hypotheses in prose, or narrate command output the user just sent; whenever the next step needs inspecting files, searching tests, editing, or running a check, act immediately while keeping chat prose before every intermediate step to 1-2 short sentences (without skipping or abbreviating the mandatory pre-commit diff audit or completion summary).
- Deduplicate `vitalio/run-block:run` mechanics across `agents/core/*` and `agents/os/posix.md`: in `agents/core/plan.md`, rename `Plan agreement & no duplicate unexecuted blocks` to `Plan agreement` and remove the duplicate unexecuted-block sentence owned by `run-block`; in `agents/core/edit.md`, remove `and avoid raw multiline strings that could break chat Markdown fences`; in `agents/core/end.md`, remove the duplicated step-error parenthetical and item `(4)` (`session-closing command in a dedicated final block`), keeping only the three universal completion summary duties; in `agents/core/lang.md`, replace `outside blocks` / `inside execution blocks` with tool-agnostic `chat prose to the user` vs `code, commands, comments, output strings, project files, documentation, and commit messages`; and in `agents/os/posix.md`, scope fail-fast (`set -euo pipefail`) and pipeline exit-code rules (`grep`/`diff` status `1`, `| head` `SIGPIPE` `141`) to standalone `.sh` scripts and shell pipelines rather than repeating `run-block` step rules.

---

### ✅ [DONE] L15: Enforce in-process test execution, fixture caching, and subprocess hygiene across coding, python, and posix rules

> - **Note:** 2026-11-25, Enforced in-process test execution, fixture cloning, and subprocess hygiene across coding, python, and posix rules

- Update `agents/coding/testing.md` to require in-process testing for same-runtime code, once-per-suite baseline fixture construction with directory cloning (or lazy creation only for tests that use the fixture), and shared temporary directories across read-only parameterized checks.
- Update `agents/coding/python/unittest.md` to prioritize in-process entrypoint invocation (`contextlib.redirect_stdout`/`redirect_stderr` and `SystemExit` capture) over `subprocess.run`, `setUpClass()` + `addClassCleanup()` + `shutil.copytree(..., symlinks=True)` for expensive directory fixtures, and shared `tempfile.TemporaryDirectory` instances across read-only `subTest` loops.
- Update `agents/coding/architecture.md` and `agents/os/posix.md` to forbid redundant child-process cascades and require idempotent environment initialization and built-in parameter expansion in sourced POSIX shell libraries.
- Update `agents/coding/work.md` and `agents/coding/review.md` audit gates to check for subprocess cascades in loops/tests and repeated expensive fixture setup in `setUp()`.

---

### ✅ [DONE] L14: Deduplicate POSIX OS rules, decouple tool leaks, and harden CI bundle validation

> - **Note:** 2026-11-25, Deduplicated POSIX OS rules, removed tool leaks, and hardened CI bundle validator

- Bump: `PATCH`
- Extract shared POSIX shell and pipeline rules into `agents/os/posix.md` (gated on `if os=linux,macos` in `agents/core.bundle`), keep `agents/os/linux.md` focused on Linux/XDG conventions and `agents/os/macos.md` on macOS BSD userland differences, remove the hardcoded Python 3.9+ leak from `agents/os/macos.md`, and keep `set -x` credential-trace prohibition solely in `agents/core/secrets.md`.
- Decouple `agents/collab/multi-repo.md`, `agents/bootstrap/scaffold.md`, and `agents/coding/{plan,work}.md` from specific external CLI names (`todo`, `context`, `TODO.md`, `agents/<tool>.md`) and deduplicate base ADR definitions against `agents/core/docs.md`.
- Harden `.github/workflows/ci.yml` to strip chained `if`/`else` tokens, validate `{var:default}` placeholders across all target `*.md` files of parameterized rules, and validate root `.context.bundle` directives.

---

### ✅ [DONE] L9: Codify ADR ownership boundary between orchestrator and child repositories in agents/collab/multi-repo.md

> - **Note:** 2026-11-24

- In `agents/collab/multi-repo.md` (under `Owning-repository backlog & mutation boundary` / `Orchestrator parent tracking & one-way dependency boundaries`), explicitly codify the two-tier `docs/adr/` ownership boundary alongside `TODO.md` ownership:
  - Repository-scoped ADRs (`<repo>/docs/adr/NNNN-<slug>.md`) covering a single repository's internal module architecture, data structures, CLI/TUI behavior, or state machines live inside that owning child repository's `docs/adr/` so the repository remains self-contained.
  - Cross-repository / ecosystem ADRs covering inter-project protocols, pipeline contracts, and orchestration standards live in the coordinating orchestrator repository's `docs/adr/`.
- Keep `agents/collab/multi-repo.md` starting with `# Description:`, free of decorative bold/italic markup, and wrapped at ~80 columns, and bump `VERSION` (`PATCH`).

---

### ✅ [DONE] L12: Decouple universal role/law.md from agents-rules catalog taxonomy

> - **Note:** 2026-11-24

- Keep agents/role/law.md focused on universal Legislative Counsel responsibilities applicable to any repository (role boundaries, proactive boundary/antinomy/bloat audit, project context bundle tailoring, and concise rule/bundle formatting).
- Move agents-rules encyclopedia taxonomy details (subtree layering, flat brick rule, and catalog authoring format) into root AGENTS.md to eliminate duplication and repository-specific leakage in role/law.md (PATCH).

---

### ✅ [DONE] L11: Remove context configuration tailoring overlap from role/design.md

> - **Note:** 2026-11-24

- Remove context bundle configuration tailoring and catalog inspection bullets from agents/role/design.md so rule and bundle tailoring belongs exclusively to role=law while role=design focuses on architecture, AGENTS.md architectural boundaries, docs/adr/ records, and backlog task creation (PATCH).

---

### ✅ [DONE] L10: Require explicit file paths on git add/commit and forbid whole-tree staging flags

> - **Note:** 2026-11-24

- Update agents/vcs/git.md to require explicit file paths on git add and git commit (git add <file>... / git commit <file>...) and forbid git add -A, git add ., git add -u, and git commit -a so concurrent or unrelated work-tree edits are never swept into a commit (PATCH).

---

### ✅ [DONE] L8: Declare chat_lang and chat_date_fmt bundle parameters and enforce let coverage in CI

> - **Note:** 2026-11-24

- Declare chat_lang and chat_date_fmt via let at the top of agents/core.bundle, and drop redundant inline key={key:default} arguments on rule directives where let already binds the default.
- Deduplicate agents/default.bundle into a two-line package entry-point alias (bundle core) and clarify the alias exception in AGENTS.md.
- Make agents/release/semver.md strictly VCS-agnostic by moving git tag -a and git push --atomic mechanics into agents/vcs/git.md and removing unused {main_branch:main} placeholders.
- Document chat_lang and chat_date_fmt in README.md under Bundle Parameters and enforce rule template placeholder let-declaration coverage in .github/workflows/ci.yml (PATCH).

---

### ✅ [DONE] L5: Document operating roles and bundle parameters in README.md

> - **Depends on:** `L7`
> - **Note:** 2026-11-24, Documented operating roles and bundle configuration parameters in README.md.

- Add a concise reference of the 5 operating roles (`design`, `plan`, `work`, `review`, `law`) and key bundle configuration parameters (`os`, `vcs`, `py_min`, `single_file_build`) in `README.md` while preserving the dynamic discovery invariant (no static file inventories).

---

### ✅ [DONE] L7: Make role inheritance explicit in coding/ and remove Python/Git/CLI leaks from core/ and coding/

> - **Note:** 2026-11-24, Explicit role inheritance in coding/ and language/VCS/CLI-agnostic core/ and coding/ rules

- In `agents/coding/coding.bundle`, make role inheritance explicit by loading `rule role/{role:}` immediately before `rule coding/{role:}` under `if role=design,plan,work,review` (relying on `context-bundle` first-occurrence ID deduplication when `core.bundle` is also loaded).
- Specialize the four language-agnostic software engineering role overlays in `agents/coding/` as explicit heirs of `agents/role/`:
  - `agents/coding/design.md`: `Role specialization (Software Architect, extends Designer)` — module boundaries, data structures, state flows, public interface contracts, algorithmic complexity/failure trade-offs, and cross-file invariants in `AGENTS.md` / `docs/adr/`.
  - `agents/coding/plan.md`: `Role specialization (Technical Lead, extends Planner)` — sequencing work along architectural seams so each task leaves the build and test suite green, keeping source module changes, modular unit tests, user-facing help/interface contracts, documentation (`README.md`, `AGENTS.md`), and any embedded capability rules together in one implementation task (without hardcoding Python `tests/test_<module>.py` or CLI `-h`/`--help`).
  - `agents/coding/work.md`: `Role specialization (Senior Software Engineer, extends Worker)` — Senior Software Engineer execution quality inside the agreed task scope (resolving root causes rather than patching symptoms, preserving module layering and data/type invariants, writing idiomatic code, paired offline unit tests, and synced interface/help and docs) plus VCS/language-agnostic `Pre-commit senior self-audit` (replacing `git diff HEAD`, `None`, and `-h`/`--help` with working-tree diff, null/empty inputs, and user-facing help/interface specs so `vcs=cvs` and non-Python stacks compose cleanly).
  - `agents/coding/review.md`: `Role specialization (Principal Code Reviewer, extends Reviewer)` — Principal-bar code and test audit covering module layering, algorithmic/state/cache invariants, edge cases, resource hygiene, domain-named offline unit tests, and stale-reference cleanup across code, tests, build/CI configs, and docs.
- Move Python-specific `tests/test_<module>.py` mirroring `src/` wording from `agents/coding/testing.md` into `agents/stack/python/unittest.md`, keeping `agents/coding/testing.md` strictly language-agnostic (modular test files mirroring source modules and domain-behavior test names without task-ID prefixes).
- Clean remaining stack/VCS leaks in `agents/core/diff-review.md` and `agents/core/docs.md` (replace Python `None` with `null/empty inputs`, `.github/workflows/` with `CI/build configurations`, and `-h`/`--help` with `user-facing help or interface specifications`).
- Keep all modified files under `agents/` starting with `# Description:`, without decorative bold/italic markup, wrapped at ~80 columns, and bump `VERSION` (`PATCH`).

---

### ✅ [DONE] L6: Refine adapters/todo-md and collab/multi-repo for post-add ID wiring and orchestrator boundaries

> - **Note:** 2026-11-23, Codified NEW vs NEXT status contract, post-add -q ID wiring, two-phase child-repo discovery and orchestrator boundaries, and worker pre-commit self-audit.

- In `agents/adapters/todo-md/backlog.md`, codify the `NEW` vs `NEXT` status contract so planning sessions never ask the user to choose between `NEW` and `NEXT`: `NEW` (default on `todo add`) is for unscoped ideas, draft items, or future milestone roots that still require planning (`role=plan`), whereas `NEXT` (`todo add --next`, `todo next <ID>`, or `todo edit <ID> --next`) is for fully scoped, user-agreed tasks with concrete acceptance criteria and dependencies ready for execution (`role=work`). When a planning, design, or review session finalizes and agrees on a task's scope, set or promote it directly to `NEXT` (or keep it `NEW` when recording an unscoped placeholder).
- In `agents/adapters/todo-md/backlog.md`, instruct agents to create tasks via `todo add` first and wire `--depends` using the actual assigned IDs returned by `todo add` (using `todo add -q` when capturing the raw `<ID>` into a shell variable via `id=$(todo add -q ...)`, since default `todo add` prints `"todo: added <ID> ([<STATUS>]) to TODO.md"`, and never guessing future IDs beforehand). Also warn that because `,` binds tighter than `->`, never splice a sequential stage `A -> B` inside a comma list (`X, A -> B, Y` parses as `(X, A) -> (B, Y)`); separate sequential stages from parallel branches with `;` (`X, Y; A -> B`).
- In `agents/core/plan.md` and `agents/collab/multi-repo.md` (`vitalio/agents-rules:orchestrator`), codify two-phase discovery and cross-repository boundaries: when a target or child repository's file tree is not yet present in session context, never guess internal module or rule file paths — inspect `context --tree <repo_dir>` and `<repo_dir>/AGENTS.md` (plus `todo projects` / `todo -p <project> show <ID>`) in the first batched discovery step before reading specific internal files in the follow-up step. Never mutate child repository source or documentation files directly from an orchestrator session (record tasks in the owning child repository's backlog instead), and keep intra-project dependency chains inside the child repository's `TODO.md` (referencing only the target child milestone in the orchestrator task rather than duplicating intra-project `proj:A -> proj:B` edges inside comma-separated cross-repo dependency lists).
- In `agents/core/diff-review.md` and `agents/coding/work.md`, strengthen worker pre-commit self-audit so `role=work` inspects `git diff HEAD` against reviewer-grade logic and quality invariants before committing: verify edge cases and error/failure paths (empty inputs, `None`, invalid arguments, operator precedence), state/cache invariants and algorithmic complexity (no redundant filesystem/network scans in loops or shared-state corruption), resource hygiene (no leaked file descriptors, subprocesses, or temp files), and negative/regression unit test coverage rather than happy-path-only assertions.
- Version bump: `PATCH`.

---

### ✅ [DONE] L2: Update adapters and documentation for renamed CLIs (todo, context, run)

> - **Note:** 2026-11-23, Renamed adapters/todo-md and updated CLI references to todo, context, and run.

- Rename `agents/adapters/todo_md.bundle` and `agents/adapters/todo_md/{work,backlog}.md` to `agents/adapters/todo-md.bundle` and `agents/adapters/todo-md/{work,backlog}.md` per `todo_flow:D8` (`docs/adr/0004-ecosystem-rename-and-cutover.md`).
- Update `agents/adapters/todo-md.bundle` to support qualified `vitalio.todo_md.*` and short `todo_md.*` upstream variables and load `adapters/todo-md/{work,backlog}`.
- Update `agents/adapters/todo-md/{work,backlog}.md`, `README.md`, and `AGENTS.md` examples to reference the renamed `todo`, `context`, and `run` CLIs (`todo <ID> | context | run`, `context --list`, `context role=law | run`).
- After pushing `origin/main`, run `context --update-cache` and update `bundle vitalio/agents-rules:adapters/todo-md` across all workspace `.context.bundle` files (`agents-rules`, `context-bundle`, `todo-md`, `run-block`, `todo-flow`, and `chrome/canary`) so subsequent sessions resolve the renamed adapter immediately.
- Acceptance criteria: all rule and bundle files under `agents/` start with `# Description:`, follow ~80-column prose wrapping, and contain no stale `todo_md`/`agents_bundle`/`.agents_bundle`/`run_block` references across `agents/`, `AGENTS.md`, `README.md`, or `.context.bundle`.

---

### ✅ [DONE] L4: Require substantive completion summary in core/end.md and role/work.md

> - **Note:** 2026-11-23, Updated agents/core/end.md and agents/role/work.md to require a substantive completion summary.

Clarify in agents/core/end.md and agents/role/work.md that the 1-2 sentence low-chatter rule applies to intermediate execution blocks, while task/session completion requires a substantive summary covering key changes, verification results, commit/release identifiers, and any newly recorded backlog items.

---

### ✅ [DONE] L3: Define README.md progressive-disclosure and CLI reference formatting rules

> - **Note:** 2026-11-23, split stack/cli into cli.bundle/help.md/docs.md, added README progressive-disclosure and cross-section help alignment rules, declared explicit bundle let defaults, and expanded role=law

- Decide taxonomic placement in role=law per AGENTS.md abstraction-promotion rules: universal progressive-disclosure README conventions (one-line tagline, concise overview without low-level protocol dumps in the intro, scenario-grouped Quick Start instead of monolithic command dumps) in agents/core/docs.md vs CLI-specific reference layout (Quick Installation, scenario-based Quick Start, and structured Commands / Options / Environment reference tables synced with -h/--help) in agents/stack/cli.md (or a dedicated rule file).
- Decide activation and role-gating so detailed README formatting rules (and stack/cli) do not bloat every session's token budget when README.md or CLI help is not being authored or modified (evaluate role gating such as role=work,review vs on-demand/file-targeted inclusion vs keeping always-on core/docs minimal).
- Keep all rule files under agents/ starting with '# Description:', plain '- Topic: instruction.' bullets, and ~80-column prose wrapping.
- Run context --update-cache after pushing so downstream repositories pick up the updated rules.

---

### ✅ [DONE] L1: Audit and slim all rules, add role=law and adapters/todo_md, drop Windows support, and migrate to agents/

> - **Depends on:** `D1`, `F42`
> - **Note:** 2026-11-23, Migrated taxonomy to agents/, added role=law, coding/, stack/python/, adapters/todo_md, release/github-ci, bootstrap, and ci.yml

- Consolidates `F20`, `F40`, `F43`, `F44`, and the ~1000-line module cohesion clarification to implement the full rule audit, deduplication, role gating, and `agents/` package migration per `todo_flow` `docs/adr/0003-task-targeted-bundle-architecture-and-atomic-rule-taxonomy.md`:
  - Standardize `agents/` as the single package root directory for all atomic rules (`.md`) and composite bundles (`.bundle`), removing `rulesets/` and `rules/` and using the unified 4-space indented `.bundle` syntax (`bundle`, `rule`, `file`, `cmd`, `prompt`, `let`, `export`, `if` / `else if` / `else`).
  - Drop Windows support: delete `os/windows.md`, remove `if os=windows` from `agents/core.bundle` / `agents/default.bundle`, and remove `install.ps1` from `agents/release/single-file-build.md`.
  - Keep all `.bundle` files in `agents-rules` as flat bricks of `rule` directives (no nested `bundle` inside `.bundle`): `agents/core.bundle` (with `default.bundle` as legacy alias) contains universal axioms (`isolation`, `start`, `secrets`, `plan`, `ssot`, `composability`, `lang lang=English`, `end`, `collab/external`), POSIX `os/{linux,macos}`, `vcs/{git,cvs}`, `if role!= -> rule role/{role:} + export role`, and role-gated `core/edit`, `core/diff-review`, and `core/docs`.
  - Add `agents/role/law.md` (`role=law`, Legislative Counsel for `L*` rule, bundle, and `AGENTS.md` tasks: precedence/conflict audit, least-specific ancestor placement, orthogonal single-axis facets, imperative testable bullets, `# Description:` header, no decorative bold/italic, ~80-col wrapping, and `{var:default}` parameterization).
  - Remove the `- Target files:` bullet requirement from `agents/role/plan.md` and `agents/role/work.md`: planners describe relevant context, files/symbols (in backticks inside natural prose bullets when known), acceptance criteria, and dependencies without a dedicated `- Target files:` metadata line or slice computation.
  - Gate mutation, diff-review, docs, and testing rules by role inside `agents/core.bundle` (`if role!= -> rule role/{role:} + export role`, `if role=work,law -> rule core/edit + rule core/diff-review`, `if role=work,design,review,law -> rule core/docs`), removing duplicated test-runner dot-progress paragraphs from `core/edit.md` and `core/diff-review.md`.
  - Extract software-engineering specifics into `agents/coding/` (`AGENTS.md`, `coding.bundle`, `architecture.md` gated on `if role=work,design,review`, `testing.md` gated on `if role=work,review` as the single canonical rule for `tests/test_<module>.py` and dot-progress runner execution, and role overlays `coding/{design,plan,work,review}.md`). In `agents/coding/architecture.md`, clarify that the ~300-800 / ~1000-line module size guideline is a pragmatic recommendation rather than a hard line-count cap: split a module only when it mixes distinct responsibilities or architectural layers, never artificially relocating cohesive helpers across modules just to keep `wc -l` under 1000.
  - Clarify in `agents/stack/cli.md` (`F43`, under `Help column alignment and width`) that the 100-column limit applies to rendered display columns / Unicode characters (verified via display-width helpers or unit tests) rather than `awk 'length($0)'`, because `mawk` measures `length($0)` in UTF-8 bytes and reports false positives on multi-byte Unicode symbols.
  - Decompose `rules/stack/python-*.md` into `agents/stack/python/` (`AGENTS.md`, `syntax.md`, `unittest.md`, `stdlib.md`, `annotations.md`, and `python.bundle` gated on `if role=work,review`) orthogonal to `agents/stack/cli.md`.
  - Add `agents/adapters/todo_md.bundle` and `agents/adapters/todo_md/{work,backlog}.md` mapping `todo_md.role`, `todo_md.prefix` (`D -> design`, `L -> law`), and `todo_md.status` (`WIP,NEXT -> work`, `NEW,QUESTION,HOLD -> plan`) to `role` and exporting `role`, `task`, and `title`.
  - Add concise `agents/release/github-ci.md` (`F40`) defining the GitHub Actions CI & Release workflow invariants (`.github/workflows/ci.yml`: `permissions: contents: write`, `test` gate verifying syntax/linters/tests and on `refs/tags/v*` checking `GITHUB_REF_NAME == "v$(tr -d '[:space:]' < VERSION)"`, and `release` job gated on `needs: test` and `if: startsWith(github.ref, 'refs/tags/v')` using `softprops/action-gh-release@v2` with `generate_release_notes: true`, keeping interactive project/CI bootstrap in `bootstrap.bundle`).
  - Add on-demand scenario bundles: `agents/bootstrap/bootstrap.bundle` (`bootstrap/scaffold.md`, `bootstrap/questionnaire.md`), `agents/release/release.bundle` (`release/semver.md`, `release/github-ci.md`, conditional `release/single-file-build.md`), and `agents/orchestrator.bundle` (`collab/multi-repo.md`).
- Create `.github/workflows/ci.yml` following `agents/release/github-ci.md` (triggering on `push` to `main` and `v*` tags and `pull_request` to `main` on `ubuntu-latest` with `permissions: contents: write`; in `test`, validating that every `.md` rule and `.bundle` starts with `# Description: `, checking that rule files and `AGENTS.md` contain no decorative bold `**...**` outside fenced/inline code, verifying that every `rule` / `bundle` reference resolves to an existing file, and on `refs/tags/v*` verifying that the tag matches `v$(tr -d '[:space:]' < VERSION)`; in `release`, publishing the GitHub Release via `softprops/action-gh-release@v2` with `generate_release_notes: true` and `files: LICENSE`), update `.ctx.bundle` / `.agents_bundle`, `AGENTS.md`, and `README.md`, wrap modified files at ~80 columns, and bump `VERSION` (`MINOR`).

---

### ❌ [CANCELED] F40: Add concise release/github-ci rule and tag-triggered GitHub Release workflow

> - **Note:** Consolidated into L1

- Create a concise atomic `rules/release/github-ci.md` rule (later migrated to `agents/release/github-ci.md` in `L1`) defining the GitHub Actions CI & Release workflow invariants (`.github/workflows/ci.yml`):
  - Keep the rule short and focused on verification and release invariants (`permissions: contents: write`, `test` gate verifying syntax/linters/tests and on `refs/tags/v*` checking `GITHUB_REF_NAME == "v$(tr -d '[:space:]' < VERSION)"`, and `release` job gated on `needs: test` and `if: startsWith(github.ref, 'refs/tags/v')` using `softprops/action-gh-release@v2` with `generate_release_notes: true`).
  - Do not bloat `rules/role/design.md` or always-on session rules with greenfield CI/Release questionnaires; interactive project/CI bootstrap belongs to the on-demand `bootstrap.bundle` (`L1`).
- Create `.github/workflows/ci.yml` in `agents-rules` following `rules/release/github-ci.md`:
  - Trigger on `push` (`branches: [main]`, `tags: ['v*']`) and `pull_request` (`branches: [main]`) on `ubuntu-latest` with `permissions: contents: write`.
  - In `test`, validate that every rule (`.md`) and ruleset/bundle (`.ruleset` / `.bundle`) starts with `# Description: `, check that rule files and `AGENTS.md` contain no decorative bold (`**...**`) outside fenced/inline code, verify that every `rule` / `ruleset` / `bundle` reference resolves to an existing file, and on `refs/tags/v*` verify that the tag matches `v$(tr -d '[:space:]' < VERSION)`.
  - In `release` (`needs: test`, `if: startsWith(github.ref, 'refs/tags/v')`), publish the GitHub Release via `softprops/action-gh-release@v2` with `generate_release_notes: true` and `files: LICENSE`.
- Wrap modified prose at ~80 columns and bump `VERSION` (`MINOR`) with an annotated release tag.

---

### ❌ [CANCELED] F20: Audit and slim all rules, add role=law and adapters/todo_md, drop Windows support, and migrate to agents/

> - **Depends on:** `D1`, `F40`, `F42`, `F43`, `F44`
> - **Note:** Consolidated into L1 per ADR 0003

- Implement the full rule audit, deduplication, role gating, and `agents/` package migration per `todo_flow` `docs/adr/0003-task-targeted-bundle-architecture-and-atomic-rule-taxonomy.md`:
  - Standardize `agents/` as the single package root directory for all atomic rules (`.md`) and composite bundles (`.bundle`), removing `rulesets/` and `rules/` and using the unified 4-space indented `.bundle` syntax (`bundle`, `rule`, `file`, `cmd`, `prompt`, `let`, `export`, `if` / `else if` / `else`).
  - Drop Windows support: delete `os/windows.md`, remove `if os=windows` from `agents/default.bundle`, and remove `install.ps1` from `agents/release/single-file-build.md`.
  - Keep all `.bundle` files in `agents-rules` as flat bricks of `rule` directives (no nested `bundle` inside `.bundle`): `agents/core.bundle` (with `default.bundle` as legacy alias) contains universal axioms (`isolation`, `start`, `secrets`, `plan`, `ssot`, `composability`, `lang lang=English`, `end`, `collab/external`), POSIX `os/{linux,macos}`, `vcs/{git,cvs}`, `if role!= -> rule role/{role:} + export role`, and role-gated `core/edit`, `core/diff-review`, and `core/docs`.
  - Add `agents/role/law.md` (`role=law`, Legislative Counsel for `L*` rule, bundle, and `AGENTS.md` tasks: precedence/conflict audit, least-specific ancestor placement, orthogonal single-axis facets, imperative testable bullets, `# Description:` header, no decorative bold/italic, ~80-col wrapping, and `{var:default}` parameterization).
  - Gate mutation, diff-review, docs, and testing rules by role inside `agents/default.bundle` (`if role!= -> rule role/{role:} + export role`, `if role=work,law -> rule core/edit + rule core/diff-review`, `if role=work,design,review,law -> rule core/docs`), removing duplicated test-runner dot-progress paragraphs from `core/edit.md` and `core/diff-review.md`.
  - Extract software-engineering specifics into `agents/coding/` (`AGENTS.md`, `coding.bundle`, `architecture.md` gated on `if role=work,design,review`, `testing.md` gated on `if role=work,review` as the single canonical rule for `tests/test_<module>.py` and dot-progress runner execution, and role overlays `coding/{design,plan,work,review}.md`).
  - Decompose `rules/stack/python-*.md` into `agents/stack/python/` (`AGENTS.md`, `syntax.md`, `unittest.md`, `stdlib.md`, `annotations.md`, and `python.bundle` gated on `if role=work,review`) orthogonal to `agents/stack/cli.md`.
  - Add `agents/adapters/todo_md.bundle` and `agents/adapters/todo_md/{work,backlog}.md` mapping `todo_md.role`, `todo_md.prefix` (`D -> design`, `L -> law`), and `todo_md.status` (`WIP,NEXT -> work`, `NEW,QUESTION,HOLD -> plan`) to `role` and exporting `role`, `task`, and `title`.
  - Add on-demand scenario bundles: `agents/bootstrap/bootstrap.bundle` (`bootstrap/scaffold.md`, `bootstrap/questionnaire.md`), `agents/release/release.bundle` (`release/semver.md`, `release/github-ci.md`, conditional `release/single-file-build.md`), and `agents/orchestrator.bundle` (`collab/multi-repo.md`).
- Update `.github/workflows/ci.yml`, `.ctx.bundle` / `.agents_bundle`, `AGENTS.md`, and `README.md`, wrap modified files at ~80 columns, and bump `VERSION` (`MINOR`).

---

### ❌ [CANCELED] F44: Simplify role/plan.md Target files rule to record only already-known files without dedicated search steps or slices

> - **Note:** Consolidated into L1 per ADR 0003

- In `rules/role/plan.md`, update the `- Target files:` bullet so the Planner records target file paths (in backticks, excluding `TODO.md`, `TODO_ARCHIVE.md`, and `AGENTS.md`) only when those files are already known from the planning discussion, without spending dedicated steps searching for target files, checking the 400-line threshold, or computing internal symbol/line slices.
- Wrap modified prose at ~80 columns and bump `VERSION` (`PATCH`).

---

### ❌ [CANCELED] F43: Clarify in rules/stack/cli.md that --help 100-column width is measured in display columns rather than mawk UTF-8 bytes

> - **Note:** Consolidated into L1 per ADR 0003

- In `rules/stack/cli.md` (under `Help column alignment and width`), note that the 100-column limit applies to rendered display columns / Unicode characters (verified via display-width helpers or unit tests) rather than `awk 'length($0)'`, because `mawk` measures `length($0)` in UTF-8 bytes and reports false positives on lines with multi-byte Unicode symbols or emoji.

---

### ❌ [CANCELED] F25: Rename project and package references from agents-rules to ctx-taxonomy

> - **Note:** vitalio/agents-rules keeps its repository and package name per todo_flow:D1/D8 (docs/adr/0003-task-targeted-bundle-architecture-and-atomic-rule-taxonomy.md)

- Rename package identity, documentation, and internal references from `agents-rules` (`vitalio/agents-rules`) to `ctx-taxonomy` (`vitalio/ctx-taxonomy`), aligned with the ecosystem rename design.
- Acceptance criteria: all docs, examples, and package references use `ctx-taxonomy` (alongside sibling names `ctx-bundle`/`cxb`, `todo-markdown`/`tmd`, `run-block`/`rxb`), `VERSION` is bumped appropriately, and repository checks pass.

---

### ✅ [DONE] F42: Add opt-in collab/commits rule and remove other-task TODO.md cleanup from role=work diff review

> - **Note:** 2026-11-22

- Remove `rules/collab/no-task-ids.md` and create `rules/collab/commits.md` (`# Description: Opt-in commit message convention with imperative subjects, trailing task IDs, and no redundant release versions`):
  - Commit subject line: write a concise single-line summary in the imperative mood without a trailing period, describing what changed and why.
  - Trailing task ID suffix: when a commit implements, plans, or closes one or more repository backlog tasks, append the task ID(s) in parentheses at the end of the subject line (`<Summary> (<ID>)` or `<Summary> (<ID1>, <ID2>)`); omit the suffix for commits not tied to a backlog task.
  - No release version in commit subject: do not include `Release vX.Y.Z:` or `(vX.Y.Z)` in the commit subject when the version is already recorded in `VERSION` and the annotated git tag `vX.Y.Z`.
  - Optional commit body: separate the body from the subject with a blank line, wrap at roughly 72-80 columns, and explain non-obvious context or rationale without restating the diff line by line.
- Resolve the rule conflict between self-reviewed diff cleanup and `role=work` scope boundaries:
  - In `rules/core/diff-review.md` and `rules/stack/python-cli.md`, remove `and active backlog tasks in TODO.md` / `and active backlog task references to the old file in TODO.md` from pre-commit stale-reference cleanup so `role=work` cleans up stale references only in code, tests, CI workflows (`.github/workflows/`), `README.md`, and `AGENTS.md`.
  - In `rules/role/work.md`, explicitly state that stale references inside other backlog tasks (`- Target files:`, symbols, line numbers) are neither inspected nor edited in `role=work` (that belongs to `role=plan`): a single repository `grep` check and a single new backlog item describing the stale reference problem without a solution are sufficient.
- Enable `rule vitalio/agents-rules:collab/commits` in `.agents_bundle` and update the usage example in `README.md` (replacing `rule vitalio/agents-rules:collab/no-task-ids` with `rule vitalio/agents-rules:collab/commits`).
- Wrap prose at ~80 columns and bump `VERSION` (`MINOR`) with an annotated release tag.

---

### ✅ [DONE] F41: Require explicit '- Target files:' bullet and drift-proof symbol slices in role/plan.md

> - **Note:** 2026-11-22

- Update `rules/role/plan.md` so the target-file closure bullet explicitly requires recording target repository files and slices on a dedicated `- Target files:` line (because `todo_md files` parses only `- Target files:` lines), prefers drift-proof symbol slices (`path:symbol` or `path:start_symbol..end_symbol`) alongside `path:start-end` for large files (`> 400` lines) so slices survive out-of-order task edits, and instructs planners not to include `TODO.md`, `TODO_ARCHIVE.md`, or `AGENTS.md` (unless `AGENTS.md` itself is being edited) in `- Target files:`.

---

### ❌ [CANCELED] F39: agents_bundle include silently ignores glob patterns

> - **Note:** Tracked in agents_bundle:F29 (glob include implementation) and agents-rules:F20 (.agents_bundle migration to include agents/**/AGENTS.md)

- Observed in session s228 with `agents_bundle` 0.15.0: `include rules/**/AGENTS.md`, `include rules/*/AGENTS.md`, and `include rules/**/*.md` exit with rc=0 and emit no fragments and no warning, while `include rules/core/AGENTS.md` emits the file as expected.
- Context: `F32` needs every scoped category `AGENTS.md` preloaded, so `.agents_bundle` currently lists `rules/core/AGENTS.md` and `rules/role/AGENTS.md` explicitly; a new category `AGENTS.md` is silently missing from every session until someone adds a line by hand.
- Impact: context that the author believes is preloaded is absent without any signal, and the failure is invisible in the bundle output.

---

### ✅ [DONE] F5: Wrap prose at ~80 columns across all remaining rule files

> - **Depends on:** `F31`, `F32`, `F34`
> - **Note:** 2026-11-21

- Wrap long lines (>80 chars) across all remaining rule files in `rules/` (`rules/collab/*.md`, `rules/core/*.md`, `rules/os/*.md`, `rules/release/*.md`, `rules/role/*.md`, `rules/stack/*.md`, `rules/vcs/*.md`) to ~80 characters per line and bump `VERSION` for a PATCH release.

---

### ✅ [DONE] F32: Add session isolation rule, forbid AI trailers, refine plan/work role protocols, and preload AGENTS.md via include globs

> - **Note:** 2026-11-21, Added session isolation and AI attribution rules, refined plan/work/design/review roles, expanded code structure axioms, and preloaded scoped AGENTS.md files

- Add `rules/core/isolation.md` (`# Description: Host-chat session isolation and external platform tool boundary`) and include `rule core/isolation` as the first entry in `rulesets/core.ruleset` (before `rule core/start`) so every bundle begins by scoping the active session to the bundle rules and workspace `AGENTS.md` files and instructing the agent not to apply any host-chat persona/domain context or invoke built-in host platform tools (such as external knowledge-base or web search) unless explicitly requested by the user.
- Update `rules/collab/external.md` (`Clean external text & two-step external changes`) to forbid adding AI co-author trailers (such as `Co-Authored-By:`), agent attribution lines (such as `Generated with...`), or tool signatures to commit messages, MR/PR descriptions, comments, or files.
- Update `rules/role/plan.md` (`Role (Planner)`):
  - Require bidirectional dependency-chain integration whenever adding or refining tasks (wiring both upstream prerequisites on the new task and downstream dependents/closing roots or milestone waves that touch the same target files or build on the capability, so tasks are not left as unintended standalone items).
  - Specify that while long-term `NEW` backlog tasks reference file paths and key symbol names in backticks (avoiding brittle line numbers across unrelated commits), once the user agrees to promote a task to `NEXT`, the planner records exact `path:start-end` line ranges in backticks for any inspected files that exceed single-file bundle size budgets so a subsequent `role=work` session bundle preloads those slices directly.
  - Scope each `role=plan` session to an atomic planning goal: once the agreed task updates, dependency edges, and priorities are persisted, committed, and pushed in `TODO*.md`, end the planning session immediately without asking which task to work on next or spawning another task session.
- Update `rules/role/work.md` (`Role (Worker)`):
  - Clarify that the active backlog task is closed only inside the final commit step (after the edit-and-diff step has completed and the printed diff has been verified clean), never inside the edit-and-diff step before diff verification.
  - When recording an out-of-scope finding as a new backlog item, describe the observed problem, context, and impact without prescribing a design/solution, assigning chain dependencies, or asking the user about chain placement or priority (which belong to `role=plan`).
  - Stage backlog additions recorded before the final code commit into that commit; if an out-of-scope item is recorded after the final code commit is already created/pushed (or in a session where no code commit follows), commit and push the backlog file update immediately so it is not left uncommitted in the working tree.
- In `.agents_bundle`, replace `$ cat AGENTS.md` with declarative `include AGENTS.md` and `include rules/**/AGENTS.md` directives so root `AGENTS.md` and all scoped category `AGENTS.md` files (`rules/core/AGENTS.md`, `rules/role/AGENTS.md`, and any future category `AGENTS.md` files) are preloaded as discrete `include` bundle fragments in every session.
- Wrap prose in `rules/core/isolation.md`, `rules/collab/external.md`, `rules/role/plan.md`, `rules/role/work.md`, and `rules/core/AGENTS.md` at ~80 columns without decorative bold/italic markup, and bump `VERSION` for a PATCH release.

- Expand `rules/core/composability.md` with universal software engineering code structure principles: modular cohesion and file-size discipline (keeping source modules under `src/` focused on a single responsibility at roughly 300-800 lines and splitting modules that exceed ~1000 lines or mix architectural layers), layered separation of concerns (separating pure data/parsing and domain/graph algorithms from TTY/ANSI rendering and CLI/I/O dispatch), focused functions at a single level of abstraction, and a single canonical algorithm per domain invariant rather than parallel implementations.

- Align `rules/role/{design,plan,work,review}.md` with `todo_flow:D6` (`docs/adr/0002-context-bundle-protocol-and-self-contained-producers.md`) so role definitions in `agents-rules` are completely self-sufficient once `todo_md.bundle` and its role-specific `prompt Mode: ...` lines are removed.

---

### ✅ [DONE] D1: Design composable role extensions and domain overlays

> - **Depends on:** `F16`, `F9`
> - **Note:** 2026-11-21, Designed composable role overlays (agents/coding/*) and orthogonal agents/stack/python/* subtree

- Explore separating universal domain-agnostic role postures in `agents/role/` (cognitive stance, artifact permissions, and handoff contracts) from domain-specific role overlays (such as `agents/coding/design.md`, `agents/coding/plan.md`, `agents/coding/work.md`, and `agents/coding/review.md`) activated automatically via `[if role=...]` inside domain bundles.
- Define how projects compose base roles with one or more domain overlays without duplicating rules or leaking software-engineering assumptions into universal roles, feeding into `F20`.
- Apply orthogonal facet decomposition (`AGENTS.md`): separate cross-language interface contracts (`cli.md`) from language subtrees (`python/syntax.md`, `python/unittest.md`, `python/stdlib.md`, `python/annotations.md`, plus a default `python.bundle` preset) so projects never rely on hybrid filenames like `python-cli.md`.

- Promote universal modular code and test architecture rules (module cohesion, ~300-800 line module budget, layered separation between parsing/domain/rendering/CLI, single canonical domain algorithms, and mirrored `tests/test_<module>.py` organization) to `core/composability.md` (or the `coding/` domain overlay), keeping `python/unittest.md` focused strictly on Python `unittest` mechanics (`unittest discover -s tests`, `tests/helpers.py`, `ast.parse()`).

---

### ❌ [CANCELED] F36: Clarify worker task-closing step and out-of-scope backlog recording in rules/role/work.md

> - **Note:** Consolidated into F32

- In `rules/role/work.md`, clarify the task completion and out-of-scope backlog recording protocol for `role=work`:
  - Close the active backlog task only inside the final commit step (after the edit-and-diff step has completed and the printed diff has been verified clean), never inside the edit-and-diff step before diff verification.
  - When recording an out-of-scope finding as a new backlog item, describe the observed problem, context, and impact without prescribing a design/solution, assigning chain dependencies, or asking the user about chain placement or priority (which belong to `role=plan`).
  - Stage backlog additions recorded before the final code commit into that commit; if an out-of-scope item is recorded after the final code commit is already created/pushed (or in a session where no code commit follows), commit and push the backlog file update immediately so it is not left uncommitted in the working tree.
- Wrap prose in `rules/role/work.md` at ~80 columns without decorative bold/italic markup, and bump `VERSION` for a PATCH release.

---

### ❌ [CANCELED] F35: Preload root AGENTS.md and scoped rules/**/AGENTS.md via include in .agents_bundle

> - **Note:** Consolidated into F32

- In `.agents_bundle`, replace `$ cat AGENTS.md` with declarative `include AGENTS.md` and `include rules/**/AGENTS.md` directives so root `AGENTS.md` and all scoped category `AGENTS.md` files (`rules/core/AGENTS.md`, `rules/role/AGENTS.md`, and any future category `AGENTS.md` files) are preloaded as discrete `include` bundle fragments in every session.
- Wrap long prose lines in `rules/core/AGENTS.md` at ~80 columns to match `AGENTS.md` and `rules/role/AGENTS.md`.

---

### ❌ [CANCELED] F33: Specify planner line-range preloading (path:start-end) on NEXT promotion and atomic planning session boundary in rules/role/plan.md

> - **Note:** Consolidated into F32

- In `rules/role/plan.md`:
  - Update the target-file closure bullet so that while long-term `NEW` backlog tasks reference file paths and key symbol names in backticks (avoiding brittle line numbers across unrelated commits), once the user agrees to promote a task to `NEXT`, the planner records exact `path:start-end` line ranges in backticks for any inspected files that exceed single-file bundle size budgets so a subsequent `role=work` session bundle preloads those slices directly.
  - Scope each `role=plan` session to an atomic planning goal: once the agreed task updates, dependency edges, and priorities are persisted, committed, and pushed in `TODO*.md`, end the planning session immediately without asking which task to work on next or spawning another task session (each subsequent task runs in its own new session).
- Verify line wrapping (~80 columns) and bump `VERSION` for a PATCH release.

---

### ❌ [CANCELED] F38: Worker has no guidance on how to record a new backlog item

> - **Note:** Consolidated into F36

- Problem: the rules describe `todo_md` mechanics, but not what a worker-authored backlog item should contain or where the worker responsibility ends. The planner decides the solution, chain placement, and priority together with the user.
- Observed in session s210: the worker wrote F36 as a ready solution (target file and wording to add) instead of describing the problem, and asked the user whether to link the new task into a chain, which belongs to the planner.
- Impact: planner discussion is pre-empted, task bodies are inconsistent between sessions, and the worker overreaches its role.

---

### ❌ [CANCELED] F37: Worker-recorded backlog items have no defined commit path when no code commit follows

> - **Note:** Consolidated into F36

- Problem: in `role=work`, `todo_md` mutations are not committed with `-c` and are expected to be staged into the final code commit. When the worker records an out-of-scope finding as a new backlog item after the final code commit is already pushed (or in any session where no code commit follows), the rules do not say what happens to the resulting `TODO.md` change.
- Observed in session s210: F36 was added after the release commit was pushed and stayed uncommitted in the working tree until the user pointed it out; the worker also asked whether to link it into a chain, which is outside the worker role (chain placement belongs to the planner).
- Impact: backlog items can stay unpublished or be lost between sessions, and the start-of-session check ignores uncommitted task-backlog changes, so the gap is not caught later.

---

### ✅ [DONE] F31: Specify --help column alignment, {prog} placeholder accounting, and <=100-col width in rules/stack/cli.md

> - **Note:** 2026-11-21

- In `rules/stack/cli.md` (`Structured -h/--help layout`), require aligned description columns within each section (accounting for the rendered program name length when `{prog}` templates are used so continuation lines align with primary descriptions) and a maximum `--help` line width of 100 columns (~80 columns for prose paragraphs).
- Wrap rule prose in `rules/stack/cli.md` at ~80 characters per line and bump `VERSION` for a PATCH release.

---

### ✅ [DONE] F34: Enforce brief between-step worker prose, in-step test runs, and domain-named test methods

> - **Note:** 2026-11-21

- In `rules/role/work.md` (`Role (Worker)`), require chat prose before each execution block across multi-step reads or staged edits to stay within 1-2 short sentences without dumping multi-point code analysis, intermediate breakdowns, or implementation plans in visible chat.
- In `rules/core/edit.md` (`Edit & pre-commit verification`) and `rules/core/diff-review.md` (`Self-reviewed diff before commit`), forbid dedicating a standalone execution step solely to running tests after an edit: run syntax checks and unit tests inside the same step immediately after any self-consistent edit, and when a large change is split across sequential steps solely to stay within output token limits (leaving code and tests temporarily out of sync, such as updating source modules in one step and test files in the next), run only syntax/build checks in intermediate steps and run the full test suite at the end of the final edit step together with `git status --porcelain` and `git diff HEAD`.
- In `rules/stack/python-cli.md` and `rules/collab/no-task-ids.md`, require unit test methods and classes in `tests/test_*.py` to be named and grouped strictly by domain behavior and component invariants (such as `test_bundle_table_hierarchy`, `test_fullscreen_info_part_cursor`, `test_clipboard_prompt_action`) without backlog task-ID prefixes (`test_f47_...`, `test_b11_...`), updating the component's domain test when a contract evolves rather than accumulating ticket-numbered test methods.
- Wrap rule prose in `rules/role/work.md`, `rules/core/edit.md`, `rules/core/diff-review.md`, `rules/stack/python-cli.md`, and `rules/collab/no-task-ids.md` at ~80 columns and bump `VERSION` for a PATCH release.

---

### ✅ [DONE] F13: Define role handoff contracts, target-file closure, and preloaded-context execution in rules/role/

> - **Depends on:** `F9`, `F16`
> - **Note:** 2026-11-20, Defined role handoff contracts, target-file closure, and preloaded-context execution across rules/role/

- Update `rules/role/plan.md` so the Planner balances task decomposition and task composition (consolidation) based on module, test, and documentation cohesion:
  - Distinguish raw ideas/design tasks (routing them to `role=design`) from ready work items.
  - Decompose large or multi-stage initiatives into sequential, self-contained tasks (keeping the original task as the terminal closing root of the dependency chain with newly extracted steps wired as its prerequisites).
  - Compose (consolidate) work into an existing open task in place rather than creating separate tasks when requirements overlap or touch the same target files, tests, and documentation in a single coherent change (merging overlapping or standalone doc-only tasks into the primary implementation task and closing duplicates with a reference to the target task).
  - Determine the full target file closure for each prioritized task (source modules, CLI help, docs, paired rules, and tests per `AGENTS.md` and active stack rules), record those file paths in the task body, and preload them into the new session context when handing off to working.
- Update `rules/role/work.md` so that when a task's target files are already preloaded in the initial session context, the agent skips a separate read-only discovery step and proceeds directly in step 1 to edits, project build/linter/test verification, and diff output (running an initial batched read step only for files not yet in context).
- Update `rules/role/design.md` and `rules/role/review.md` so Designer records module-boundary and file-coupling invariants in `AGENTS.md` for downstream planning/working, and Reviewer verifies those project-specific `AGENTS.md` invariants alongside task specifications, keeping wording strictly tool-agnostic, and release a PATCH version.

---

### ✅ [DONE] F4: Support greenfield project bootstrap and tool-agnostic wording in role/design

> - **Note:** 2026-11-20

- Update `rules/role/design.md` so that when designing a new project from scratch, once the design is agreed with the user, the agent creates the target project directory, initializes version control, and scaffolds `AGENTS.md`, project context configuration, and the initial project task backlog before committing the initial scaffold.
- Clarify in `rules/role/design.md` that raw ideas and architectural explorations enter the backlog as design tasks for `role=design`, and once agreed are closed after recording architectural invariants in `AGENTS.md` and creating actionable implementation tasks.
- Replace the hardcoded `.agents_bundle` filename in `rules/role/design.md` with tool-agnostic wording so `rules/role/` complies with `AGENTS.md` and `rules/role/AGENTS.md` taxonomic invariants, and release a PATCH version.

- Specify in `rules/role/design.md` that when a design decision involves complex protocols, trade-offs, or multi-component rationale too detailed for `AGENTS.md`, the agent records a concise Architecture Decision Record in `docs/adr/NNNN-<slug>.md` (context, decision, rejected alternatives, consequences) and references it in backticks in downstream implementation tasks.

---

### ✅ [DONE] F30: Require modular test files in tests/ and shared fixtures in tests/helpers.py

> - **Note:** 2026-11-20

- In `rules/stack/python-cli.md`, add a modular test organization requirement: split unit tests across domain- or module-focused `tests/test_<module>.py` files mirroring `src/` modules (rather than accumulating all tests into a single monolithic `tests/test_<project>.py`), and place shared base `unittest.TestCase` classes, in-process CLI runners, and fixtures in `tests/helpers.py` (without a `test_` prefix so `unittest discover -s tests` loads the target script once and does not execute the base class standalone).
- Note in `rules/stack/python-cli.md` that when splitting an existing large test file into modular `tests/test_*.py` files, agents should slice test methods programmatically on disk using `ast.parse()` (`node.lineno`..`node.end_lineno`) rather than re-emitting test bodies in chat output.
- Verify prose wrapping (~80 columns) and bump `VERSION` for a PATCH release.

---

### ✅ [DONE] F29: Sync with origin before starting work and push release tags atomically

> - **Note:** 2026-11-20, Updated rules/vcs/git.md and rules/release/semver.md to require upstream git sync before work/backlog mutations and atomic release tag pushes

- Update `rules/vcs/git.md` to require syncing with the upstream remote (`git pull --ff-only`, or `git fetch` + `git status -sb` when local edits exist) before starting a task or modifying the backlog, pausing on branch divergence before making commits or bumping `VERSION`, and wrap prose at ~80 characters per line.
- Update `rules/vcs/git.md` and `rules/release/semver.md` to push release branches and tags atomically (`git push --atomic origin {main_branch:main} "v$ver"`) so a rejected branch push never leaves an orphaned release tag on the remote.
- Release a PATCH version in `VERSION`.

---

### ✅ [DONE] F28: Preserve live dot-progress test output and forbid piping test runners through tail/head/grep

> - **Note:** 2026-11-19, Updated rules/core/edit.md, rules/core/diff-review.md, and rules/stack/python-cli.md to preserve live dot-progress test output and forbid piping test runners through tail, head, or grep

- Update `rules/core/edit.md` and `rules/core/diff-review.md` to replace "emit a single concise summary line" with requiring compact live progress indicators (such as per-test `.` dots followed by the summary line) and explicitly forbid piping test runner output through `tail`, `head`, or `grep` (or suppressing it via redirection), which buffers live progress and truncates failure tracebacks.
- Update `rules/stack/python-cli.md` (`Concise unittest execution`) to require running `python3 -m unittest discover -s tests` directly without piping to `tail`/`head`/`grep` or wrapping in custom `verbosity=0` runners so `.` progress indicators stream live as tests execute.
- Keep prose wrapped at ~80 characters per line and release a PATCH version in `VERSION`.

---

### ✅ [DONE] F23: Add portable multi-repository coordination rule and orchestrator bundle preset

> - **Note:** 2026-11-20

- Add a universal, tool-agnostic rule (for example `rules/collab/multi-repo.md` or `rules/role/multi-repo-plan.md`) defining cross-repository task decomposition and dependency boundaries: detailed implementation tasks belong in each owning repository's backlog, while the coordinating repository records a parent task linking all child tasks via dependencies and keeps cross-repository dependency edges out of standalone child repositories.
- Add `rulesets/orchestrator.ruleset` (migrating to `agents/orchestrator.bundle` under `F20`) exporting the multi-repository coordination rule so orchestrator repositories can compose it directly without duplicating prose in local `AGENTS.md` files.
- Follow `AGENTS.md` formatting conventions (`# Description:` header, plain `- Topic: instruction.` bullets, ~80-char line wrapping, no tool-specific names), update `README.md` if needed, and bump `VERSION` for a MINOR release.

---

### ✅ [DONE] F24: Remove bundle vitalio/run_block from .agents_bundle and README.md

> - **Note:** 2026-11-19

- Remove `bundle vitalio/run_block` from `.agents_bundle` and the `.agents_bundle` usage example in `README.md` once `run_block` embeds its own block execution rules.

---

### ✅ [DONE] F9: Rename role/execute to role/work

> - **Note:** 2026-11-19

- Rename `rules/role/execute.md` to `rules/role/work.md` with `Universal Worker role` description and `- Role (Worker):` heading.
- Update `rules/role/AGENTS.md` and `rules/role/plan.md` to replace `execute`/`executing` role references with `work`/`working`, ensure `README.md` omits explicit role inventories per `AGENTS.md`, and release a new MINOR version.

---

### ✅ [DONE] F16: Rename role/audit to role/review with two-stage quality gate

> - **Note:** 2026-11-19

- Rename `rules/role/audit.md` to `rules/role/review.md` with `Universal Reviewer role` description and `- Role (Reviewer):` heading.
- Structure `rules/role/review.md` as a two-stage review: first verify objective compliance (passing tests and linters, task specification fulfillment, active workspace rules, SSOT, and documentation sync), stopping early on blockers; once the objective gate passes, evaluate architecture, module boundaries, readability, security, performance, and user-facing polish.
- Update `rules/role/AGENTS.md` to replace `audit`/`auditing` with `review`/`reviewing`, remove the explicit role list from `README.md` per `AGENTS.md` directory-listing rules, and release a new MINOR version.

---

### ✅ [DONE] F27: Clarify SemVer planning rules and version notation in rules/release/semver.md

> - **Note:** 2026-11-19

- Update `rules/release/semver.md` to explicitly forbid hardcoding concrete version numbers in tasks, plans, or backlog items ahead of implementation (specify only the bump level `PATCH`, `MINOR`, or `MAJOR` and compute the next version dynamically from `VERSION` at release time).
- Unify the `PATCH` and `MINOR` pattern examples in `rules/release/semver.md` from `0.Y.Z+1` and `0.Y+1.0` to `X.Y.Z+1` and `X.Y+1.0` for consistency with `MAJOR` (`X+1.0.0`) and `PRE-RELEASE` (`X.Y.Z-...`).
- Clarify that bumping `VERSION` dynamically inside the guarded commit step before final build, tests, commit, and tag does not require an extra diff-review round-trip.
- Keep wording strictly tool-agnostic, wrap prose at ~80 characters per line, avoid decorative bold/italic emphasis per `AGENTS.md`, and release a PATCH version per `rules/release/semver.md`.

---

### ✅ [DONE] F26: Add bounded edit-stage rule to avoid oversized output blocks

> - **Note:** 2026-11-19, Added bounded edit-stage rule to core/edit and multi-stage diff clarification to core/diff-review

- Update `rules/core/edit.md` to require bounding the size of any single edit step or emitted patch/literal so a response never risks exceeding chat output limits; when a change spans many files or requires large edits, split the work into sequential, self-consistent stages (for example module by module, or implementation then tests and docs), running syntax checks and compact tests between stages as needed.
- Update `rules/core/diff-review.md` to clarify that when a task is implemented across multiple edit stages, full `git status --porcelain` and `git diff HEAD` output for pre-commit self-review is emitted once all planned edit stages are complete (while intermediate stages may still run syntax checks and compact test suites).
- Keep wording strictly tool-agnostic (no references to sibling tools), wrap prose at ~80 characters per line, avoid decorative bold/italic emphasis per `AGENTS.md`, and release a PATCH version per `rules/release/semver.md`.

---

### ✅ [DONE] F18: Define responsibility split between README.md and AGENTS.md in core/docs

> - **Note:** 2026-11-19

- Add `rules/core/docs.md` (1–3 plain-text `- Topic: instruction.` bullets per `rules/core/AGENTS.md`, keeping domain-independent framing with items such as CLI flags, environment variables, or I/O protocols as illustrative examples where applicable) defining the separation of concerns between `README.md` (external public contract: purpose, installation, interfaces/configuration, protocols, and integration examples) and `AGENTS.md` (concise internal engineering guide: module boundaries, cross-file invariants, negative constraints, and build/test verification steps).
- Forbid duplicating `README.md` tutorials, marketing descriptions, or full reference tables inside `AGENTS.md`, keeping `AGENTS.md` focused on repository-specific delta knowledge an agent cannot infer from the file tree.
- Define the role of `docs/adr/` (Architecture Decision Records) in `rules/core/docs.md` as the place for detailed architectural rationale and rejected alternatives, keeping `AGENTS.md` concise and actionable while referencing relevant `docs/adr/*.md` paths in task descriptions.
- Move the documentation synchronization and `AGENTS.md` plain-text formatting clauses out of `rules/core/edit.md` into `rules/core/docs.md` (updating `# Description:` in `rules/core/edit.md` accordingly, while keeping the ~80-character prose-wrapping clause in `rules/core/edit.md`) so documentation rules live in one canonical place without duplication.
- Include `rule core/docs` in `rulesets/core.ruleset` (or the corresponding core bundle if executed after F20), follow `AGENTS.md` formatting conventions, bump `VERSION` for a new MINOR release, and tag the release.

---

### ✅ [DONE] F19: Extract internal task ID restriction from collab/external into a separate opt-in rule

> - **Note:** 2026-11-19, Extracted internal task ID restriction to collab/no-task-ids and released v0.12.0

- Remove the internal task ID restriction from `rules/collab/external.md` and move it into a separate opt-in rule (`rules/collab/no-task-ids.md`) so projects can include it only when they want to hide task IDs in commits and external updates.
- Keep `rulesets/default.ruleset` (or the corresponding default bundle if executed after F20) and `README.md` in sync, and release a new MINOR version.

---

### ✅ [DONE] F6: Group bundle directives at the top of .agents_bundle

> - **Note:** 2026-11-19

- Move `bundle vitalio/todo_md` to the top of `.agents_bundle` alongside `bundle vitalio/agents_bundle` before `ruleset`, `rule`, and `$ <cmd>` directives (already supported since `agents_bundle` v0.12.2).
- Keep the `.agents_bundle` usage example in `README.md` in sync.

---

### ✅ [DONE] F12: Define pre-release versioning convention in release/semver

> - **Note:** 2026-11-19, Added PRE-RELEASE clause to rules/release/semver.md and bumped VERSION to 0.11.1

- Add an optional `PRE-RELEASE` clause (`X.Y.Z-alpha.N`, `X.Y.Z-beta.N`, `X.Y.Z-rc.N` starting at `N=1`) to `rules/release/semver.md` for experimental or staged builds when explicitly requested, specifying that pre-release identifiers attach to the upcoming target version `X.Y.Z` and are stripped without re-bumping `X.Y.Z` upon final release.
- Bump `VERSION` for a PATCH release.

---

### ✅ [DONE] F22: Split python-cli into a base rule and opt-in Python extension rules

> - **Note:** 2026-11-16

Found while evaluating `stack/python-cli` for canary; it cannot be connected as is. Keep only the universal base in `stack/python-cli` and move specifics into opt-in extension rules.

- Base `rules/stack/python-cli.md`: keep `ast.parse` syntax verification, offline unit tests for every CLI flag and behavior in `tests/test_*.py`, `python3 -m unittest discover -s tests` without `-q`, `-v`, `-b`, and the unit test hygiene, diagnostics, and filesystem isolation bullets. Add that code under test writing to stderr must be captured with `contextlib.redirect_stderr` so the progress line stays clean. Drop the standard-library-only invariant, the `from __future__ import annotations` requirement, and the `py_min` parameter; update `# Description:` so it no longer claims zero dependencies. Third-party clients (such as boto3) are replaced by stubs in tests.
- New `rules/stack/python-stdlib.md`: opt-in invariant to use only the Python 3 standard library, for dependency-free tools.
- New `rules/stack/python-annotations.md` with `{py_min:3.9}`: require `from __future__ import annotations` only in files whose annotations use syntax newer than `{py_min}` (such as `X | None` below 3.10) or forward references; not required for files without annotations.
- Update `README.md` (usage example with `py_min=3.9`) so consumers add the new `rule` lines when they need the removed invariants, and release a MINOR version.
- Do the move atomically in one commit so the rules never contradict each other. Related: `F5` wraps these files.

Clarifications agreed during planning:
- `rules/stack/python-annotations.md`: with `release/single-file-build`, the
  `from __future__ import annotations` import stays once in the header of the
  assembled file (`src/header.py`) and covers all modules; modules under `src/`
  do not carry their own import. Document that annotations evaluated at
  runtime (dataclasses, `get_type_hints`) are not fixed by this import.
- `README.md`: drop `py_min=3.9` from the `stack/python-cli` line and show the
  `stack/python-stdlib` and `stack/python-annotations py_min=3.9` lines.
- `rules/stack/python-stdlib.md` also covers `build.py` and tests.
- Base `rules/stack/python-cli.md`: say that third-party clients are replaced
  by stubs in tests (`unittest.mock.patch.dict` on `sys.modules`) and that
  tests never touch the network.
- Check: `agents_bundle rule` renders `python-cli` without `py_min`, and
  `python-annotations py_min=3.9` substitutes the parameter. Release `0.11.0`.
  Consumers refresh the package cache once per machine afterwards.

---

### ❌ [CANCELED] F11: Remove leftover .bundle authoring references from AGENTS.md

> - **Note:** Superseded by F20: rulesets are being replaced by .bundle files

- Remove '.bundle' references from AGENTS.md lines 22 and 30 since agents-rules only hosts rules/ and rulesets/ after moving tool bundles to their own repositories in v0.10.0.

---

### ✅ [DONE] F10: Specify structured --help layout and complete option listings in stack/cli

> - **Note:** 2026-11-16

- Update `rules/stack/cli.md` to require structured `Usage:`/`Commands:` and `Options:` sections in `-h`/`--help` output (showing short/long flag forms, argument placeholders, defaults, and side effects such as Git commits or network calls) rather than burying flags in prose or listing partial option sets.

---

### ✅ [DONE] F21: Remove redundant test start-indicator requirement from core and stack rules

> - **Note:** 2026-11-16

- Remove the requirement to print a start/progress indicator (such as `Running unit tests...`) before running tests from `rules/core/edit.md`, `rules/core/diff-review.md`, and `rules/stack/python-cli.md`, while preserving concise pass summaries and full diagnostics/tracebacks on failure.
- Bump `VERSION` (`PATCH`) and release the updated rule set.

---

### ✅ [DONE] F17: Use default unittest verbosity 1 for dot progress instead of -q

> - **Note:** 2026-11-16, Updated Concise unittest execution in rules/stack/python-cli.md

- Update `Concise unittest execution` in `rules/stack/python-cli.md` to run `python3 -m unittest discover -s tests` (default verbosity `1`, without `-q`, `-v`, or `-b`/`--buffer`) instead of `-q` (`verbosity=0`), so `unittest` emits compact `.` progress indicators per test on a single line followed by the summary while still keeping unexpected test stdout unbuffered and visible.

---

### ❌ [CANCELED] F7: Verify completed task specification compliance in role/audit

> - **Note:** Superseded by F16: renamed role/audit to role/review with two-stage verification

- Update rules/role/audit.md so that when auditing a completed task or commit, the auditor verifies that the implementation, tests, and documentation fulfill all requirements of the task specification alongside all active workspace rules.

---

### ✅ [DONE] F15: Add unit test output hygiene and failure diagnostics rules in stack/python-cli

> - **Note:** 2026-11-15, Added unit test output hygiene, failure diagnostics, and filesystem isolation rules to rules/stack/python-cli.md

- Update `rules/stack/python-cli.md` with unit test authoring rules for `tests/test_*.py`:
  - Capture expected CLI `stdout`/`stderr` (`contextlib.redirect_stdout`, `redirect_stderr`, or `subprocess.run(..., capture_output=True)`), manage files and subprocesses with `with` context managers to prevent `ResourceWarning`, and strip temporary debug `print()` calls before committing.
  - Include diagnostic context (`msg=proc.stderr` or captured output) when asserting subprocess exit codes or side effects and use `with self.subTest(...):` for parameterized cases, without requiring redundant `msg=` on plain value assertions where `unittest` diffs already suffice.
  - Isolate filesystem operations inside `tempfile.TemporaryDirectory` without mutating the repository working tree or user environment.
- Follow `AGENTS.md` formatting conventions (plain bullet list, ~80-character line wrapping, no decorative bold/italic emphasis) and bump `VERSION` for a `PATCH` release (`0.10.4`).

---

### ✅ [DONE] F14: Standardize concise test runner output with start indicator and full failure details

> - **Note:** 2026-11-15, Standardized concise test-runner output rules across core/edit, core/diff-review, and stack/python-cli

- Update `rules/core/edit.md` and `rules/core/diff-review.md` to define balanced test-execution output rules: print a brief start/progress indicator before running the test suite, emit a single concise summary line when all tests pass (avoiding verbose per-test output across large suites), and display full diagnostics and tracebacks only on test failure.
- Update `rules/stack/python-cli.md` with an idiomatic offline `unittest` invocation pattern matching the concise-on-pass / verbose-on-failure rule without altering test assertions or hiding unexpected stdout inside tests.
- Wrap all updated rule prose at ~80 columns and follow `AGENTS.md` plain-bullet formatting rules.

---

### ✅ [DONE] F1: Bootstrap .agents_bundle and TODO.md and refine semver/todo_md release rules

> - **Note:** 2026-11-14

- Add .agents_bundle and initialize TODO.md / TODO_ARCHIVE.md in agents-rules.
- Require staging task-backlog updates (--no-commit) before the release commit so release tags point to HEAD.
- Clarify PATCH and MINOR criteria for rule/ruleset/bundle changes in rules/release/semver.md.

---

### ✅ [DONE] F2: Move tool bundles to tool repositories and remove --agents from stack/cli rule

> - **Note:** 2026-11-14

---

### ✅ [DONE] F3: Align core/plan and role/execute for pre-agreed backlog tasks

> - **Note:** 2026-11-14, Aligned core/plan, role/execute, and core/start for pre-agreed backlog tasks

- Update `rules/core/plan.md` so high-level plan + waiting for user agreement is required when task scope is not yet agreed, and explicitly forbid emitting a plan and file modifications (or code dumps) in the same message.
- Update `rules/role/execute.md` so that for an already-agreed backlog task, after batched file inspection the agent proceeds directly to the edit/test/diff step without outputting a redundant implementation plan or code in chat prose (pausing only on blockers or conflicts).
- Update `rules/core/start.md` so uncommitted changes limited to project task-backlog files do not block starting an execution session on the queued task.

---

### ✅ [DONE] F8: Scope file reads and recursive searches to target directories in core/plan

> - **Note:** 2026-11-15, Scoped file reads and recursive searches to target directories in core/plan

- Update `rules/core/plan.md` so file reads and searches are scoped to the current working repository (or specific known project/cache paths) and recursive searches (`grep -r`, `find`, etc.) across `$HOME`, parent directories, or `/` are forbidden.
