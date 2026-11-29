# Description: todo-md worker working-tree handoff (vcs_mode=tree) without VCS commit, tag, or push
- Working-tree handoff (`vcs_mode=tree`): Once verification checks and the
  pre-commit diff audit pass with zero defects, close the task via
  `{cmd:todo} --done <ID> -m "<summary>"` (transitioning to `🔎 [REVIEW]`, or
  `{cmd:todo} --done --archive <ID> -m "<summary>"` when
  `{done_target:REVIEW}` is `DONE`) and leave all deliverable changes
  uncommitted in the working tree without running VCS commit, tag, or push
  commands.
