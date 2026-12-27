# Description: todo-md work/law working-tree handoff (vcs_mode=tree) without VCS commit, tag, or push
- Working-tree handoff (`vcs_mode=tree`): Once verification checks and the
  pre-commit diff audit pass with zero defects and any loaded crystallization
  audit has printed a zero-findings pass, close any active task not returned
  to a blocked state or to the planner via
  `{{cmd:todo}} --done <ID> -m "<summary>"` (adding `--archive` when
  `{{done_target:REVIEW}}` is `DONE`) and leave all deliverable or rule
  changes uncommitted in the working tree without running VCS commit, tag, or
  push commands.
