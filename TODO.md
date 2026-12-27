### 🔎 [REVIEW] L62: Add neutral-content core rule

> - **Note:** Added agents/core/neutral.md (neutral wording, no internal tool or host names or absolute home paths, public tools only when needed, no shipped denylist) and loaded it unconditionally from core.bundle after core/external; catalog CI passes

Add a declarative core rule that keeps repository content neutral.

Scope:
- New `agents/core/neutral.md` with a `# Description:` first line, loaded unconditionally from `agents/core.bundle` next to `core/external`.
- Invariant: tracked files, task texts, commit messages and external descriptions use neutral wording and never name internal tools or hosts or contain absolute home paths. Public tools that the reader needs to understand or reproduce the content may be named. No project denylist is shipped in the repository.
- The rule is declarative only: it contains no commands and no VCS/OS/tool names; any verification (for example a home-path search) stays at project level.
- The owning company name is not part of the rule.
- `agents/core/external.md` stays unchanged.

Acceptance criteria:
- Catalog CI validation passes.
- `context --list` shows the new rule description and `core` bundle includes it.
- `agents/core/` stays free of specific languages, OS/VCS commands and external tool names.
