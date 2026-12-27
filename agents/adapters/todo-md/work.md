# Description: todo-md work/law task activation, intermediate WIP progress persistence, review remediation, and out-of-scope backlog recording
- `todo` `work`/`law` activation & review remediation: When executing an
  active task `<ID>` in `role=work` or `role=law`, mark it `WIP` via
  `{{cmd:todo}} --status <ID> WIP` in the first execution step if it is not
  already `WIP`. When the task card contains a
  `- Review (... — changes requested):` section (or existing in-scope commit or
  working-tree state for `<ID>`), preserve the `Delivered & verified` work and
  execute the `To fix` remediation checklist rather than redoing completed
  work from scratch. Record unrelated out-of-scope findings as unlinked `NEW`
  tasks (without `--depends`) via
  `{{cmd:todo}} --add <PREFIX> "<title>" -b "<problem and impact>"` (whereas
  newly discovered child prerequisite tasks during orchestrator milestone
  verification are recorded as `NEW` in the owning child repository's backlog
  and wired into the coordinating parent task via `--depends`, and the parent
  is reset from `WIP` to `NEXT` so it returns to a blocked state).
- Intermediate `WIP` progress persistence: When pausing or ending a session
  while a multi-step `WIP` task remains incomplete (and not returned to a
  blocked state), persist progress via
  `{{cmd:todo}} --status <ID> WIP -m "<progress>"` — and when task details
  changed, read `{{cmd:todo}} <ID>` and update the body via
  `{{cmd:todo}} --edit <ID> -b ...` or `{{cmd:todo}} --append <ID> -b ...`
  preserving its existing formatting — instead of calling
  `{{cmd:todo}} --done <ID>`.
