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
