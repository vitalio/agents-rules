# Description: GitHub Actions CI & tag-triggered GitHub Release workflow invariants (.github/workflows/ci.yml) and post-push remote CI/release verification (gh)
- CI verification gate (`.github/workflows/ci.yml`): Trigger on `push` to
  `main` and `v*` tags and `pull_request` to `main` with
  `permissions: contents: write`. In the `test` job, run project verification
  checks and tests on a single runner (`ubuntu-latest`) or an OS matrix (such
  as `[ubuntu-latest, macos-latest]`), and on `refs/tags/v*` verify that the
  pushed tag matches `VERSION`
  (`GITHUB_REF_NAME == "v$(tr -d '[:space:]' < VERSION)"`).
- Tag-triggered GitHub Release job: Gate the `release` job on `needs: test` and
  `if: startsWith(github.ref, 'refs/tags/v')`, publishing the GitHub Release
  via `softprops/action-gh-release@v2` with `generate_release_notes: true` and
  attaching the project's distributable release artifacts.
- Post-push CI & release verification: After pushing commits or an annotated
  `vX.Y.Z` release tag to a GitHub remote in a repository with
  `.github/workflows/` (when `gh` CLI is available and authenticated; if
  unavailable or unauthenticated, state in the completion summary that remote CI
  verification was skipped), resolve the newly triggered workflow run ID(s) for
  the pushed commit SHA via `gh run list --commit <sha>` (waiting briefly if not
  yet registered, and including both the branch and `vX.Y.Z` tag runs on atomic
  release pushes), verify each run to completion via non-interactive
  `gh run watch <run-id> --exit-status`, and on `vX.Y.Z` tag pushes verify
  GitHub Release publication via `gh release view vX.Y.Z`. If remote CI fails or
  skips release publication, inspect failed logs via
  `gh run view <run-id> --log-failed`, resolve in-scope failures in a new pushed
  commit within active role authority (re-verifying remote CI without rewriting
  pushed history or moving an already-pushed `vX.Y.Z` tag without explicit user
  approval), record a blocking follow-up backlog task for any unresolved CI or
  `vX.Y.Z` release failure, and report any remote failure immediately rather
  than treating a fire-and-forget `git push` as verified delivery.
