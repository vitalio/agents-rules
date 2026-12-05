# 🎯 [NEXT] L26: Forbid cross-repository ADR and task references in child repository task bodies

- Bump: `PATCH`
- Tighten self-contained child task body and ADR reference boundaries in `agents/collab/multi-repo.md` and `agents/collab/docs.md`:
  - In `agents/collab/multi-repo.md` (`Owning-repository backlog, ADR & mutation boundary`), explicitly require child repository task bodies to remain 100% self-contained within the child repository's `Workdir`: inline all required contract details directly into the child task specification and never reference orchestrator or sibling repository names, paths, tasks, or `docs/adr/*.md` files inside a child repository's `TODO.md` prose (keeping cross-repository ADR references exclusively in the orchestrator's `TODO.md`).
  - In `agents/collab/docs.md` (`Architecture Decision Records (docs/adr/)`), clarify that downstream tasks reference relevant `docs/adr/*.md` paths within the same repository (`in downstream tasks of the same repository`).
- Verify `AGENTS.md` and rule formatting (`<= 80` columns).
