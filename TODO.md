### ⚪ [NEW] L43: Make the release procedure explicit: bump source, mandatory release on pass, CI visibility

DRAFT, scope to be agreed.

Evidence: in one project the reviewed tasks that carried a `- Bump:` line were released with a `vX.Y.Z` tag, while reviewed tasks without that line (and every task of two newer projects) were archived with no `VERSION` bump and no tag. In another project CI stayed red for two days with nobody noticing, because the post-push CI check was removed.

Proposed changes (rules only, `agents/release/semver.md`, `agents/adapters/todo-md/review-push.md`, `agents/adapters/todo-md/work-push.md`, `agents/adapters/todo-md/hygiene.md`):
1. Define the declarative `- Bump: PATCH|MINOR|MAJOR` task line as the canonical bump source; planners add it to every F/B task of a project with active `release` rules that changes shipped deliverables.
2. When the line is absent on a passed task that changed shipped deliverables, the reviewer derives the bump from the SemVer rules instead of skipping the release; tasks that change only backlog, ADRs or tests need no release.
3. State the release as mandatory (not optional) on pass under `vcs_mode=push`, and say the reviewer reports explicitly when no release was cut and why.
4. Decide whether the reviewer reads the CI state of the latest pushed commit (read-only) before releasing and reports a red state without blocking.
