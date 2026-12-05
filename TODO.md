# 🎯 [NEXT] L28: Require English in tests, fixtures, and examples in core/locale

- Bump: `PATCH`
- Tighten `agents/core/locale.md` (`Language & date locale`) so the `{{lang:English}}` rule explicitly covers tests, test fixtures, sample inputs/headers, and task or documentation examples alongside code, comments, output strings, project files, docs, and commit messages:
  - Explicitly forbid non-English prose, quotes, and non-English language tags or sample headers in repository files, translating any quoted user examples before writing them to disk.
  - Note that multi-byte UTF-8 or wide-character tests should use short neutral Unicode tokens (for example `café` or `日本語`) rather than chat-language text.
- Acceptance criteria:
  - `agents/core/locale.md` remains concise (`<= 80` columns, no decorative `**`, no language/tool specifics) and passes the `.github/workflows/ci.yml` catalog verification checks.

# 🎯 [NEXT] L26: Forbid cross-repository ADR and task references in child repository task bodies

- Bump: `PATCH`
- Tighten self-contained child task body and ADR reference boundaries in `agents/collab/multi-repo.md` and `agents/collab/docs.md`:
  - In `agents/collab/multi-repo.md` (`Owning-repository backlog, ADR & mutation boundary`), explicitly require child repository task bodies to remain 100% self-contained within the child repository's `Workdir`: inline all required contract details directly into the child task specification and never reference orchestrator or sibling repository names, paths, tasks, or `docs/adr/*.md` files inside a child repository's `TODO.md` prose (keeping cross-repository ADR references exclusively in the orchestrator's `TODO.md`).
  - In `agents/collab/docs.md` (`Architecture Decision Records (docs/adr/)`), clarify that downstream tasks reference relevant `docs/adr/*.md` paths within the same repository (`in downstream tasks of the same repository`).
- Verify `AGENTS.md` and rule formatting (`<= 80` columns).
