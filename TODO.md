### 🔎 [REVIEW] L63: Route all agent rule changes, including shipped rules, to role=law

> - **Note:** Route all rule, bundle, and AGENTS.md changes to role=law, including shipped rule files; specify F -> L split and Bump line for L tasks

Problem: planner, law, and todo-md backlog rules exclude shipped or exported
rule files from `role=law` ("that do not modify project deliverables",
"without modifying project deliverables", `Bump:` only on `F`/`B`), so a
change to a shipped rule file gets misrouted to an `F` task, and `role=law`
cannot edit `agents/` in this catalog without contradicting itself.

Changes:
- `agents/role/plan.md`: route every change to agent rules, bundles, bundle
  composition, rule taxonomy, or `AGENTS.md` to `role=law`, whether the rule
  files are local or shipped/exported; drop "routine local rule sync" from
  the `role=work` task cohesion list; split mixed changes into a `role=work`
  task for code/tests/docs and a dependent `role=law` task for the rule text
  (`F -> L`).
- `agents/role/law.md`: allow modifying shipped rule and bundle files; keep
  non-rule deliverables (code, tests, docs) routed to `role=work`.
- `agents/adapters/todo-md/backlog.md`: `L` covers all rule, bundle, and
  `AGENTS.md` tasks, local or shipped (drop "standalone").
- `agents/adapters/todo-md/hygiene.md`: add `- Bump:` to every task that
  changes shipped deliverables, including `L` tasks.

Acceptance criteria:
- No rule under `agents/` conditions `role=law` routing on whether rule files
  are shipped deliverables.
- `role=law` scope explicitly includes shipped rule/bundle files and excludes
  non-rule deliverables.
- Mixed code-plus-rule changes are specified as `F -> L` split.
- `Bump:` line requirement applies to `L` tasks changing shipped files.
- Catalog CI validation passes.

- Bump: PATCH

Agreed refinements:
- The `F -> L` prefix pair lives in `agents/adapters/todo-md/backlog.md`;
  `agents/role/plan.md` states the split without tool-specific prefixes.
- `role=law` may sync the documentation that describes the changed rules
  (`README.md` role entry), consistent with the documentation-sync rule.
