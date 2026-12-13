# 🎯 [NEXT] L30: Clarify bootstrap rules for existing repositories, dynamic .context.bundle assembly, and AGENTS.md boundaries — *Follow-up from work-tunnel bootstrap review*

- Update agents/bootstrap/questionnaire.md and agents/bootstrap/scaffold.md to cover both greenfield repositories and initializing context-bundle in an existing repository.
- Explicitly require dynamic composition in .context.bundle (referencing vitalio/agents-rules bundles/rules) rather than running context --compile into AGENTS.md by default.
- Clarify that AGENTS.md (or local agents/*.md rules) must contain only concise project-specific rules and constraints, never compiled package dumps, and ask the user how to structure rules/bundles before scaffolding.
- Acceptance criteria: agents/bootstrap/ rules clearly distinguish dynamic .context.bundle assembly from --compile and define existing-repo initialization.
