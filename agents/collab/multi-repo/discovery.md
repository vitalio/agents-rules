# Description: Two-phase discovery of a child repository before reading its internal files
- Two-phase child-repository discovery: When a target or child repository's
  file tree is not yet present in session context, never guess internal file or
  rule paths — inspect the child repository's file tree,
  `<repo_dir>/AGENTS.md`, and active backlog in the first batched discovery
  step before reading specific internal files in the follow-up step.
