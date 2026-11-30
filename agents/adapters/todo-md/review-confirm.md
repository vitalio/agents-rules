# Description: todo-md user-confirmed review disposition (review_mode=confirm) for task review and project drift audits
- Task review disposition (`task!=`, `{{task:<ID>}}`): Claim the active review
  in the first step via
  `{{cmd:todo}} --status <ID> REVIEW -m "reviewing: <existing_note>"` batched
  with project verification checks. Upon completing the two-stage audit,
  present the audit report and proposed `{{cmd:todo}}` actions in the reply
  first and wait for user confirmation before mutating the backlog:
  - Pass (all in-scope Stage 1 and Stage 2 criteria satisfied): Once confirmed,
    archive the verified task as `✅ [DONE]` via
    `{{cmd:todo}} --done <ID> -m "<review summary>"` (recording any out-of-scope
    findings as `NEW` via
    `{{cmd:todo}} --add <PREFIX> "<title>" -b "<problem and impact>"`).
  - Fail (any in-scope defect or unfulfilled acceptance criterion): Never
    archive the task as `DONE` or spawn separate bug tickets for in-scope
    defects. Once confirmed, return the same task `<ID>` to `🎯 [NEXT]` via
    `{{cmd:todo}} --promote <ID> -m "changes requested: <reason>"` and append a
    structured remediation block via `{{cmd:todo}} --append <ID> -b ...` headed
    `- Review (<short_sha or uncommitted worktree> — changes requested):`
    containing `Delivered & verified:` (what is already implemented in
    `<short_sha>` or the working tree and must be preserved) and `To fix:`
    (numbered remediation checklist with backticked file paths, symbols,
    evidence, and acceptance criteria).
- Holistic project or rule drift audit (`task=`): When auditing a project,
  subsystem, or rule catalog without a target task ID, present the findings in
  the reply first and, once confirmed by the user, record discovered defects,
  cross-component drift, or rule mismatches in `TODO.md` via
  `{{cmd:todo}} --add <B|L|D|F> "<title>" -b "<problem, evidence, and impact>"`.
