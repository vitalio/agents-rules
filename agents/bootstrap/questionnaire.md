# Description: Interactive project, rule-structure, and CI/Release bootstrap questionnaire for greenfield and existing repositories
- Bootstrap discovery & alignment (greenfield or existing repository): Before
  creating or modifying `.context.bundle`, `AGENTS.md`, or local `agents/*`
  files, inspect the existing repository tree (when present) and run
  `context --list` to discover available packages, bundles, and rules. Ask the
  user to confirm: (1) project purpose and target domain bundles/rules;
  (2) how project rules should be structured (concise `AGENTS.md` delta vs
  local `agents/*.md` rules or exported `.bundle` bricks); and (3) packaging
  model, license, task backlog, and CI/release workflows when missing.
