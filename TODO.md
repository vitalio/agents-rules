### 🔎 [REVIEW] L43: Make the release procedure explicit: bump source and mandatory release on pass

> - **Note:** Defined Bump line source and mandatory release on pass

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

### 🔎 [REVIEW] L44: Gate release and irreversible publishing on the resulting task status and explicit consent

> - **Note:** Gated release and irreversible publishing on the resulting status and explicit consent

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

### 🎯 [NEXT] L45: Export handoff mode variables to the session header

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
