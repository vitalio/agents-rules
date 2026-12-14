# Description: Interactive project, rule-structure, and CI/Release bootstrap questionnaire for greenfield and existing repositories
- Bootstrap alignment (greenfield or existing repository): Before creating or
  modifying `.context.bundle`, `AGENTS.md`, or local `agents/*` files, inspect
  existing repository files (when present) and ask the user to confirm:
  (1) project purpose and target `vitalio/agents-rules` bundles/rules;
  (2) how project-specific rules should be structured (`AGENTS.md` delta vs
  local `agents/*.md` rules or `.bundle` files); and (3) packaging model,
  license, task backlog, and CI/release workflows when not yet configured.
