### ✅ [DONE] L51: Orchestrator reads a managed project AGENTS.md as a description of that project, not as instructions for its own session

> - **Depends on:** `L49`
> - **Note:** 2026-12-27, review passed: child AGENTS.md read on demand as description only, integrated into the discovery rule without duplication; catalog CI checks pass; PATCH release

Problem: an orchestrator session works with all managed projects at once. When it reads the AGENTS.md of one project to understand it, the invariants and constraints there can be mistaken for rules of the orchestrator session itself, which would apply one project rules to all the others.

Required outcome: the orchestrator guidance states that the AGENTS.md of a managed project is read on demand, when work concerns that project, and only as a description of that project (its philosophy, boundaries, invariants and verification) used to write correct tasks and to check integration. It never changes the behavior of the orchestrator session and never applies to other projects. Nothing from these files is loaded automatically into every orchestrator session.

Acceptance criteria:
- The orchestrator guidance expresses this without duplicating or contradicting the existing discovery guidance.
- The catalog checks of the repository pass.

---

### ✅ [DONE] L57: Crystallization audit leaves no verifiable trace and is skipped in law sessions

> - **Note:** 2026-12-27, Review pass: three-part printed crystallization audit gated before edit, commit, and closure steps; separate from diff audit; handoff rules aligned; catalog checks pass

- Bump: `PATCH`
- Problem: in a law session the loaded iterative crystallization audit was not run as an explicit per-step pass. The agent wrote one combined audit at the end that merged the three-gate diff audit with the crystallization audit, and made several edit-and-diff steps (including ones with wrapping and wording defects) without a fresh pass after each. Root causes: (a) the rule says "after every edit" and "before commit" but ties the pass to no concrete moment, while the reply between steps is limited to a few sentences; (b) the pre-commit diff audit has a similar shape and is taken as a substitute; (c) the rule defines no verifiable form, so a skipped audit cannot be told from a performed one; (d) the loop ends on a pass with zero findings, but printing that pass is not required.
- Required outcome (invariant): every audit pass printed in chat names integrity, consistency, and non-redundancy separately, each with a concrete finding or an explicit statement that there is none; no further edit-and-diff step and no commit or closure step is emitted until a pass with zero findings on the latest diff has been printed.

Acceptance criteria:
- The crystallization audit rule requires the three named parts in every pass and a printed zero-findings pass on the latest diff before any commit or closure step.
- The pre-commit diff audit and the crystallization audit are stated as separate passes, with no wording that lets one stand in for the other.
- No contradiction or duplication remains between the rule, the legislative role rules, and the diff review rule.
- The catalog checks of the repository pass.

---

### ✅ [DONE] L49: Orchestrator records child tasks in general terms as NEW and leaves details to the project planner

> - **Depends on:** `L55`
> - **Note:** 2026-12-27, Review pass: orchestrator child tasks are recorded in general terms as NEW; the rule lives in collab/multi-repo, with a matching readiness exception in todo-md hygiene; catalog CI checks and todo --check pass. Residual note: role/plan keeps its generic file-recording clause, and the more specific multi-repo rule governs child tasks.

Principle: when an orchestrator records a task in a managed project backlog, it states what is needed and why, in general terms, and leaves the task as NEW. The planner inside the owning project has more context about that project; it refines the details, wires the dependencies inside the project, and promotes the task to NEXT.

Stays with the orchestrator (not left to the planner):
- Requirements the user has explicitly agreed (for example default behaviors and limits), stated as behavior.
- Contracts between repositories (names and meaning of options, entries or messages that two repositories must agree on), stated as what the interface promises, not how it is implemented.
- Acceptance criteria at the level of observable behavior.

Left to the project planner and executor: file and module choice, internal structure, test layout, ordering of tasks inside the project, and readiness (NEW to NEXT).

Required outcome: the orchestrator guidance and any conflicting guidance about task readiness and about the detail level of child task bodies agree with this principle, without duplicated or contradicting rules. Cross-repository dependency edges stay in the orchestrator backlog and may point at NEW tasks (they simply stay blocked until promotion).

Acceptance criteria:
- A child task written under the new guidance contains no file or module names and no implementation steps, is NEW, and still carries the agreed requirements and cross-repository contracts.
- No remaining rule demands file-level context in child task bodies or immediate NEXT status for orchestrator-created tasks.
- The catalog checks of the repository pass.

---

### ✅ [DONE] L55: Bootstrap role: interview, minimal project files, and first design and legislative tasks

> - **Depends on:** `L50`
> - **Note:** 2026-12-27, review passed: bootstrap role with interview, minimal scaffold, hand-off tasks and shared authoring criteria; no fixed bundle list remains; catalog checks pass

Problem: the bootstrap entry runs in the design role, so the first AGENTS.md is written without the authoring criteria, and the bootstrap guidance lists the bundle composition of a coordinating repository explicitly, which goes stale when the composition changes.

Required outcome:
- Bootstrap is its own role, visible in the session header.
- It interviews the user about project purpose, rules to load, and whether a separate design stage is needed; then creates a minimal .context.bundle, AGENTS.md and TODO.md without overwriting existing files. The initial AGENTS.md holds only what the interview established (purpose, philosophy, verification commands if known), with no architecture that is not yet designed.
- When a design stage is needed it records a design task (NEXT) containing the interview requirements, and a legislative task (NEW) that depends on the design task and refines the project bundle, AGENTS.md and local rules after the design.
- This is the one exception to the rule that only the legislative role edits AGENTS.md.
- The explicit list of bundles for a coordinating repository is removed from the guidance; the composition is derived from the catalog.

Acceptance criteria:
- A bootstrap session on an empty repository ends with the three project files and the two linked tasks.
- No duplicated bundle composition remains in the guidance.
- The catalog checks of the repository pass.

---

### ✅ [DONE] L50: Advisor roles (plan, design, law) change nothing without explicit agreement with the user

> - **Depends on:** `L52`
> - **Note:** 2026-12-27, Review pass: advisor posture is one core rule for plan, design and law; role and backlog wording deduplicated; commit step limited to the active task; catalog checks pass. Released as MINOR (new core rule)

Problem: in the planning, design and legislative roles the agent is an advisor, but it has recorded backlog tasks and changed rules after discussion messages that were not instructions. The user expects to be involved in every decision in these roles and to correct the course before anything is written.

Required outcome: in these roles the agent changes backlog tasks and rule or guidance files only after the user explicitly instructs it to record specific content. Questions, discussion and statements of need are not instructions. The agent first states options with a recommendation, asks for decisions one at a time, and then records exactly what was agreed and nothing more. The agent becomes an executor only on a direct instruction.

Acceptance criteria:
- The guidance of the three roles agrees on this posture without duplicated or contradicting rules.
- The catalog checks of the repository pass.

---

### ✅ [DONE] L52: Edit project AGENTS.md only in the legislative role; other roles escalate through a task

> - **Depends on:** `L48`
> - **Note:** 2026-12-27, review pass: AGENTS.md edits limited to the legislative role; escalation criteria exist once in collab/docs; catalog checks pass

Problem: roles that do not load the AGENTS.md authoring guidance (worker, planner, designer) edit AGENTS.md and add implementation detail, records of single incidents, and copies of rules the session already loads.

Required outcome: only the legislative role edits a project AGENTS.md. The one exception is the initial creation of the file by the bootstrap role. Any other role that finds a needed change records a legislative task instead of editing, stating the problem, the evidence, and the proposed invariant in one sentence (no ready text).

Allowed reasons to escalate: a new invariant or negative constraint that must survive any refactor and cannot be inferred from code, README or help output; a changed boundary between components; a changed verification command; a stale or contradicting statement.
Not allowed reasons: descriptions of how things work, lists of files or modules, feature descriptions, records of single incidents.
The legislative role may close an escalation as not an invariant, with a note.

Acceptance criteria:
- Guidance that places AGENTS.md edits into worker tasks, or lets the planning and design roles edit or commit AGENTS.md, is aligned with this rule without duplicated or contradicting text.
- The escalation criteria exist once and are visible to every role that can escalate.
- The catalog checks of the repository pass.

---

### ✅ [DONE] L48: Review this repository AGENTS.md against the strengthened authoring rules

> - **Depends on:** `L47`
> - **Note:** 2026-12-27, Review passed: AGENTS.md meets law.md checklist (no file/function names, no restated rules, no stale refs); catalog CI passes; no release, AGENTS.md is not a shipped deliverable

Review `AGENTS.md` of this repository against the audit checklist in `agents/role/law.md` (allowed content, forbidden content, refactor test).

Scope of edits to `AGENTS.md`:
- Shrink the introductory paragraph: drop the restatement of workflow, locale, Git, authoring and release rules that the session already loads from bundles.
- Remove file names (the thin alias bundle, the standalone bootstrap bundle, the CI workflow file); describe those exceptions by role instead.
- Reduce the CI gate item to one invariant: every change to `agents/`, `.context.bundle`, or `AGENTS.md` must pass the catalog CI validation; drop the enumeration of internal checks.
- Reduce the `L*` / `role=law` item to a one-line routing rule.
- Keep the taxonomy principles and the dynamic discovery rule unchanged.
- Delete removed detail by default; add a `docs/adr/` record only if valuable rationale would otherwise be lost.

Acceptance criteria:
- `AGENTS.md` passes every item of the `agents/role/law.md` checklist: no file, module or function names, no restatement of loaded rules, no implementation walk-throughs, no stale references.
- The catalog CI checks pass.
- No release bump: only `AGENTS.md` (and optionally an ADR) changes, no shipped deliverables.

---

### ✅ [DONE] L47: Strengthen AGENTS.md authoring rules: no implementation details

> - **Note:** 2026-12-27, Pass: authoring checklist in law role audit, docs split rule tightened without duplication; catalog CI checks pass

Problem: project AGENTS.md files grew implementation details (source module and file names, function and class names, per-module responsibilities, step-by-step behavior). They go stale on refactors and duplicate code and README content. The existing documentation split rule forbids per-file inventories, but is too weak to prevent this.

Required (targets: agents/collab/docs.md and the AGENTS.md audit points in agents/role/law.md; keep rules at the highest valid level):
- Allowed in AGENTS.md: product and architectural philosophy, cross-file invariants, negative constraints, boundaries between components, and verification commands.
- Forbidden: names of source files, modules, functions, classes or private helpers; per-module responsibilities; algorithm or protocol walk-throughs; copies of README or --help content. Such detail belongs in code docstrings, README, or a docs/adr record.
- State the test: an invariant must stay true after any internal refactor that keeps behavior.
- Add AGENTS.md review criteria to the law role audit so every AGENTS.md edit is checked against the list.

Acceptance criteria:
- Rule text in the 1-4 imperative bullets format; catalog CI checks pass.
- No duplication with the existing documentation split rule (replace or tighten it).

Additional required:
- Forbid restating in AGENTS.md rules that the session already loads from bundles; AGENTS.md carries only the delta specific to the project.
- The detailed authoring criteria live in guidance loaded for the legislative role; the other roles see only a short escalation rule (recorded in a separate task), not the full criteria.

---

### ❌ [CANCELED] L46: Orchestrator rule: wire intra-project dependencies when recording a batch of child tasks

> - **Note:** 2026-12-26, Superseded by L49: the project planner wires dependencies inside the project; the orchestrator records tasks in general terms as NEW

Problem: the multi-repository rule says intra-project dependency chains live in the child repository backlog, but nothing requires the orchestrating agent to create them at the moment it records several tasks in one child repository. Tasks that edit the same files, tables or contracts were left without dependencies and showed as ready in parallel.

Required (target: agents/collab/multi-repo.md, extending the existing bullet about intra-project chains instead of adding a new one):
- When recording two or more tasks in one child repository, check them for shared artifacts (files, option or config tables, documented contracts) and wire dependencies inside that child backlog at creation time, ordering by the readiness of what each task needs.
- After a batch, list the child backlog and confirm no ready tasks remain that edit the same artifacts.
- The orchestrator backlog references only the end of each child chain.
- Check the vertical hierarchy (core, role, collab) for an existing backlog-hygiene rule and avoid duplicating it.

Acceptance criteria:
- The rule text stays within the 1-4 imperative bullets format and the catalog CI checks pass.
- No duplicated or contradicting rule elsewhere in agents/.

---

### ✅ [DONE] L45: Export handoff mode variables to the session header

> - **Note:** 2026-12-25, Review passed: adapters export Done-Target, Vcs-Mode, Review-Mode; verified derived values for work/law/review, explicit overrides, empty for plan; README documents; CI checks pass

- Bump: `PATCH`
- Affected files: `agents/adapters/todo-md.bundle`, `agents/adapters/todo-md-lite.bundle`, `README.md` (variable and header reference), and the rule catalog checks of this repository if they list these bundles.
- Problem: `done_target` and the derived `vcs_mode` (and `review_mode`) decide which handoff rule is loaded (commit, push, or tree; auto or confirm review) but are never exported, so the session header omits them. An agent has to infer the effective mode from the rule texts or guess it; a session acted against its own `vcs_mode=commit` handoff rule and asked the user for values the bundle already determines.
- Change (bundles and docs only):
  1. Export `done_target` and `vcs_mode` from both todo-md adapter bundles, after the point where `vcs_mode` is derived, so the session header shows `Done-Target` and `Vcs-Mode` with the effective values; export `review_mode` from `todo-md.bundle` when it applies to the active role.
  2. Verify with `context` that the exported values are the derived ones (explicit parameter, default, and role/VCS-derived cases) and that nothing is exported when the variable is empty.
  3. Document the new header lines in `README.md` next to the variable descriptions, without duplicating the derivation rules.
- Out of scope: any change to the derivation logic itself or to the handoff rules.
- Acceptance criteria:
  - The session header of each adapter shows the effective handoff variables for `role=work|law|review` and `.vcs=git|cvs`.
  - `README.md` documents the headers; the repository's own verification checks (including the 80-column and rule catalog checks) pass.

---

### ✅ [DONE] L44: Gate release and irreversible publishing on the resulting task status and explicit consent

> - **Note:** 2026-12-25, Reviewed: closure gating, consent and release-on-DONE wording consistent, CI validation passes; released in v0.32.4

- Bump: `PATCH`
- Affected files: `agents/core/diff-review.md`, `agents/release/semver.md`, `agents/adapters/todo-md/work-push.md`, one more core rule for the abort-consent point chosen after reading `agents/core/plan.md`, `agents/core/start.md`, and `agents/vcs/git.md` (no tool, OS, or VCS command names in `core/`), and the rule catalog checks of this repository if they list these rules.
- Problem: a `role=law` session ran with `done_target=REVIEW` and the derived `vcs_mode=commit`, whose loaded rule (`work-commit.md`) forbids a `VERSION` bump, a release tag, and a push. The session still bumped `VERSION`, tagged `v0.32.3`, and pushed, while `todo --done` left the task in `REVIEW` (the release belonged to the reviewer's pass). Root causes: (a) the active handoff rule was never named or checked before the closure step, and the mode is derived implicitly (its visibility is tracked by L45); (b) one closure block ran commit, tag, and push with no check of the resulting task status in between; (c) a user-aborted step was re-emitted after a short ambiguous reply without asking why it was rejected; (d) the push-mode release condition "task transitions to `DONE`" does not say that it is judged by the status resulting from `todo --done`.
- Change (rules only, imperative wording):
  1. `core/diff-review.md` (guarded closure steps): before a closure step, identify the active handoff rule and perform only the publishing actions it permits; run irreversible actions (version bump, tag, push) only after verifying the result of the preceding closure command.
  2. `work-push.md`: release only when the task lands in `DONE` (`done_target=DONE`), judged by the status after the `todo --done` call; with `done_target=REVIEW` cut no release and state "release deferred to review" in the task note and the final summary.
  3. `semver.md`: the release is cut only by the handoff that moves the task to `DONE` (the reviewer pass when a work session hands off to `REVIEW`); a session that leaves the task in `REVIEW` never releases. `semver.md` stays the only place defining bump kinds.
  4. Core rule (single place, no duplication of the destructive-operation guards in `vcs/git.md`): after the user aborts or rejects a proposed step, do not re-emit it unchanged; establish why it was rejected first, and never treat a short ambiguous reply as consent to an irreversible action (tag, push, release, deletion).
- Out of scope: the already published `v0.32.3` tag and its commit (kept as is by user decision); exporting handoff variables into the session header (L45); no change to `review-push.md` or `work-commit.md` unless an inconsistency with the new wording is found.
- Acceptance criteria:
  - The four changes are stated without conflicting or duplicated wording across `diff-review.md`, `semver.md`, `work-push.md`, `review-push.md`, `work-commit.md`, and the chosen core rule.
  - The repository's own verification checks (including the 80-column and rule catalog checks) pass.

---

### ✅ [DONE] L43: Make the release procedure explicit: bump source and mandatory release on pass

> - **Note:** 2026-12-25, Reviewed: rules consistent, CI validation passes; released in v0.32.3

- Bump: `PATCH`
- Affected files: `agents/release/semver.md`, `agents/adapters/todo-md/review-push.md`, `agents/adapters/todo-md/work-push.md`, `agents/adapters/todo-md/hygiene.md`, and the rule catalog checks of this repository if they list these rules.
- Problem: under `vcs_mode=push` the release (dynamic `VERSION` bump, single-file artifact rebuild, annotated `vX.Y.Z` tag) is described only as something to include "when a task transitions to DONE under active release rules". The bump kind comes from a declarative `- Bump:` task line that no rule defines or requires. Reviewers that read the rules loosely archive passed tasks without any release: projects whose tasks lack the line have gone many reviews, or their whole history, without a tag.
- Change (rules only, imperative wording that leaves no room for a silent skip):
  1. Define the `- Bump: PATCH|MINOR|MAJOR` task line as the canonical bump source (declarative metadata, never a concrete version). Planners add it to every `F`/`B` task of a project with active `release` rules that changes shipped deliverables.
  2. When a task passes review (or is completed by a work session with `done_target=DONE`) and changed shipped deliverables, the release is mandatory: bump `VERSION`, rebuild the configured artifact, commit, create the annotated tag and push them together. If the `- Bump:` line is absent, derive the bump kind from the SemVer rules rather than skipping the release.
  3. Tasks that change only backlog files, ADRs, tests or other non-shipped files need no release.
  4. When no release is cut for a passed task, state the reason in the final summary and in the task note.
- Out of scope: no CI-state check is added to review or work handoffs; the reviewer's own verification run is the gate before a release.
- Acceptance criteria:
  - The four rule files state points 1-4 without conflicting wording; `semver.md` remains the only place defining bump kinds.
  - The repository's own verification checks (including the 80-column and rule catalog checks) pass.

---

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

- ✅ [DONE] L34: Quote --grep="({{task}})" in agents/adapters/todo-md.bundle review diff preloading — *2026-12-15, Quoted --grep="({{task}})" in agents/adapters/todo-md.bundle* · depends: `L24 -> L31`
- ✅ [DONE] L33: Include vitalio/context-bundle:bundle directive reference rule in role=law and bootstrap.bundle — *2026-12-15*
- ✅ [DONE] L32: Require committing and pushing modified child-repository backlog files and auditing workspace status in orchestrator sessions — *2026-12-15*
- ✅ [DONE] L31: Migrate agents/*.bundle if/elif conditions to canonical |, and/or, and unary key/!key syntax — *2026-12-14, Migrated agents/\*.bundle conditions, rule/doc references, and CI validator to canonical |, and/or, and unary key/!key syntax, and tightened pre-commit crystallization gate in role/law*
- ✅ [DONE] L30: Clarify bootstrap rules for existing repositories, dynamic .context.bundle assembly, and AGENTS.md boundaries — *2026-12-14, Follow-up from work-tunnel bootstrap review*
- ✅ [DONE] L29: Document intermediate WIP progress persistence in adapters/todo-md/work — *2026-12-06, Tighten child task isolation, artifact locale, and WIP persistence*
- ✅ [DONE] L28: Require English in tests, fixtures, and examples in core/locale — *2026-12-06, Tighten child task isolation, artifact locale, and WIP persistence*
- ✅ [DONE] L26: Forbid cross-repository ADR and task references in child repository task bodies — *2026-12-06, Tighten child task isolation, artifact locale, and WIP persistence*
- ✅ [DONE] L27: Decouple code-heavy core rules and split lightweight todo-md bricks for non-code repositories — *2026-12-05, Add code=0 gate in core.bundle and lightweight adapters/todo-md-lite bundle*
- ✅ [DONE] L25: Crystallize AGENTS.md delta and align design/release rule boundaries — *2026-11-30, crystallized AGENTS.md delta and aligned design/release rule boundaries*
- ✅ [DONE] L24: Implement configurable work/review handoff bricks (done_target, review_mode, vcs_mode), review diff preloading, and project drift audit rules — *2026-11-30, Implemented configurable work/review handoff bricks, review diff preloading, core/isolation reasoning boundary, core/external promotion, and catalog crystallization* · depends: `L23`
- ✅ [DONE] L23: Adopt .os/.vcs/.workdir builtins, bind todo -C {todo_md.dir} for external ticket workspaces, and scope external TODO.md commits — *2026-11-30, Adopted .os/.vcs/.piped/.workdir builtins, bound {todo_md.cmd:todo} -C {todo_md.dir:}, and scoped external TODO.md commits*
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
