# Description: todo-md worker local commit handoff (vcs_mode=commit) without version bump, tag, or push
- Local commit handoff (`vcs_mode=commit`): In the final guarded commit step
  (after the printed diff passes the three-gate audit), run
  `{cmd:todo} --done <ID> -m "<summary>"` to transition the task from
  `🔵 [WIP]` to `🔎 [REVIEW]` (or `{cmd:todo} --done --archive <ID> -m "<summary>"`
  when `{done_target:REVIEW}` is `DONE`) and record a local VCS commit
  (`<Summary> (<ID>)`) without bumping `VERSION`, creating a release tag, or
  pushing to remote. When `TODO.md` resides inside `Workdir`, stage `TODO.md`
  (and `TODO_ARCHIVE.md` if modified) atomically with the deliverable files;
  when `TODO.md` lives in an external ticket workspace outside `Workdir`,
  stage only target repository files in `Workdir`.
