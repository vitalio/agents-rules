# Description: todo-md lifecycle integration for role=work (WIP activation, atomic --done to REVIEW on commit, and out-of-scope --add)
- `todo` worker lifecycle: Start the active task with
  `{cmd:todo} --status <ID> WIP` in the first execution step when it is not
  already `WIP`. Run `{cmd:todo} --done <ID>` only inside the final guarded
  commit step (after the printed diff has been audited and verified clean) to
  transition the code task from `🔵 [WIP]` to `🔎 [REVIEW]` for `role=review`
  verification. When `TODO.md` resides inside `Workdir`, commit `TODO.md`
  atomically with the deliverable; when `TODO.md` lives in an external ticket
  workspace outside `Workdir`, `{cmd:todo} --done <ID>` updates the external
  task files in place and the deliverable VCS commit in `Workdir` stages only
  target repository files.
- Out-of-scope backlog items: Record out-of-scope findings via
  `{cmd:todo} --add <PREFIX> "<title>" -b "<problem and impact>"` (as `NEW`
  without `--depends`), and stage `TODO.md` into the final commit when
  `TODO.md` resides inside `Workdir` (or commit and push in-repo `TODO.md`
  immediately if no deliverable commit follows).
