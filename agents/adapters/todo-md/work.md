# Description: todo-md worker task activation, review remediation preservation, and out-of-scope backlog recording
- `todo` worker activation & review remediation: Start the active task with
  `{{cmd:todo}} --status <ID> WIP` in the first execution step when it is not
  already `WIP`. When the task card contains a
  `- Review (... — changes requested):` section (or existing in-scope commit or
  working-tree state for `<ID>`), preserve the `Delivered & verified` work and
  execute the `To fix` remediation checklist rather than redoing completed
  work from scratch. Record any out-of-scope findings as `NEW` (without
  `--depends`) via
  `{{cmd:todo}} --add <PREFIX> "<title>" -b "<problem and impact>"`.
