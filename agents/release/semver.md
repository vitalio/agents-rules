# Description: Semantic Versioning rules (canonical VERSION source, PATCH / MINOR / MAJOR / PRE-RELEASE bump notation, and dynamic release-commit versioning)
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
