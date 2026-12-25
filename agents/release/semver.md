# Description: Semantic Versioning rules (canonical VERSION source, PATCH / MINOR / MAJOR / PRE-RELEASE bump notation, dynamic release-commit versioning, `- Bump:` task line, and mandatory release on pass)
- Versioning & releases (SemVer):
  - `PATCH` (`X.Y.Z+1`) — bugfixes, wording or formatting tweaks, rule
    refinements, and documentation updates.
  - `MINOR` (`X.Y+1.0`) — backward-compatible new features, commands/options,
    or new rules/bundles.
  - `MAJOR` (`X+1.0.0`) — breaking changes or only when explicitly requested.
  - `PRE-RELEASE` (`X.Y.Z-alpha.N`, `X.Y.Z-beta.N`, `X.Y.Z-rc.N`, starting at
    `N=1`) — optional identifier for experimental or staged builds when
    explicitly requested; attach it to the upcoming target version `X.Y.Z` and
    strip it without re-bumping `X.Y.Z` upon final release.
- Canonical `VERSION` & release-commit bump: Store the canonical SemVer string
  in `VERSION`. Ahead of release, specify only the bump notation (`PATCH`,
  `MINOR`, or `MAJOR`, with optional `PRE-RELEASE`), and compute the next
  `VERSION` dynamically inside the guarded release-commit step (without an
  extra diff-review round-trip) so the annotated `vX.Y.Z` tag points to the
  release commit.
- Bump source (`- Bump:` task line): Record the bump kind of every task that
  changes shipped deliverables as a declarative `- Bump: PATCH|MINOR|MAJOR`
  task line (never a concrete version); when the line is absent, derive the
  kind from the bump definitions above instead of skipping the release.
- Mandatory release on pass: When a task changing shipped deliverables
  reaches its final done state (a review pass, or direct completion without a
  review handoff), that handoff must cut the release: bump `VERSION`, rebuild
  any configured artifact, commit, create the annotated tag, and push them
  together. Only the handoff that sets the final done state releases: a
  session that leaves the task awaiting review never does, and handoffs that
  neither tag nor push cut no release. Tasks changing only backlog files,
  ADRs, tests, or other non-shipped files need none. Whenever a passed task
  gets no release, state the reason in the final summary.
