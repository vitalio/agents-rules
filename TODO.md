### 🎯 [NEXT] L66: Include full text of touched files in the crystallization vertical hierarchy

Problem: the `Vertical hierarchy` bullet in `agents/core/crystallization.md`
lists the bundles, cross-layer counterparts, same-step rules, and the project
`AGENTS.md` around a touched file, but not the touched file itself, so an audit
pass can be run on the diff hunks alone and miss duplication or contradiction
with the untouched parts of the same rule or `AGENTS.md` file.

Change: extend the `Vertical hierarchy` bullet of `agents/core/crystallization.md`
so the hierarchy starts with the full current text of every touched file, not
only its diff, keeping the existing "Read every file of the hierarchy" sentence
as the single read requirement.

Acceptance criteria:
- `agents/core/crystallization.md` states that the vertical hierarchy includes
  the full current text of each touched file, in one sentence or clause, without
  duplicating the requirement in `agents/role/law.md` or other files.
- The file keeps its `# Description:` header accurate and stays within the
  1-4 bullet format of `agents/role/law.md`.
- `README.md` wording about the crystallization audit stays consistent (update
  only if it describes the hierarchy scope).
- Catalog CI validation passes.

- Bump: PATCH
