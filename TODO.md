# 🎯 [NEXT] L21: Update adapters/todo-md for REVIEW status role mapping and todo --<cmd> CLI contract

- Depends on: L20
- Bump: `MINOR`
- In `agents/adapters/todo-md.bundle`, map `else if todo_md.status=REVIEW` to `let role=review` so `todo REVIEW -B | context | run` and `todo <ID> -B | context | run` on `🔎 [REVIEW]` tasks automatically activate `role=review`.
- In `agents/adapters/todo-md/work.md` and `agents/adapters/todo-md/backlog.md`, update all `todo` command references to the `--<cmd>` contract (`todo --status <ID> WIP`, `todo --done <ID>`, `todo --add <PREFIX> "<title>" ...`, `todo --edit <ID> ...`, `todo --promote <ID>`, `todo --check`) and document the `WIP -> REVIEW -> DONE` handoff (`role=work` runs `todo --done <ID>` to transition code tasks to `🔎 [REVIEW]`; `role=review` runs `todo --done <ID>` or `todo --done REVIEW` to archive verified tasks as `✅ [DONE]`, or `todo --promote <ID>` + `todo --append <ID>` when returning findings).
- Update `README.md` examples if needed and verify CI validation passes.
