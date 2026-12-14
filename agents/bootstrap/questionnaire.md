# Description: Interactive project, rule-structure, and CI/Release bootstrap questionnaire for greenfield and existing repositories
- Bootstrap alignment (greenfield or existing repository): Before creating or
  updating `.context.bundle`, `AGENTS.md`, or local `agents/*` files, inspect
  existing repository files (when present) and ask the user to confirm the
  project purpose, target `vitalio/agents-rules` bundles and rules (such as
  `core`, `lang/python`, `cli`, `adapters/todo-md`, `release`, and `collab/*`),
  how project-specific rules and local bundles should be structured (`AGENTS.md`
  delta vs local `agents/*.md` rules), and any packaging, license, or
  CI/release workflow needs.
