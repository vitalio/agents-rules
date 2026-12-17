# Description: Bounded edit step size (<= ~150-200 lines), natural-seam staging, compact boundary anchors, in-memory validation, ~80-column wrapping, doc sync, and same-step verification
- Bounded edit step size & natural-seam staging: Keep each edit step script
  compact (`<= ~150-200` lines of script and patches per turn, accounting for
  reasoning token overhead) so a single response never risks mid-block output
  truncation. When a task modifies multiple modules, adds substantial unit
  tests, or updates documentation alongside large changes, split edits across
  sequential steps along natural seams — for example, updating target source
  modules (`src/`) with fast syntax or targeted checks first, then completing
  remaining modules, unit tests (`tests/`), and documentation sync in follow-up
  steps.
- Documentation sync & same-step verification: Keep project documentation,
  user-facing specifications, and local agent instructions in sync within the
  same change whenever modifying behavior, options, or rules. Never dedicate a
  standalone execution step solely to running checks after an edit: run full
  project verification inside the same step immediately after a single-step
  edit, and when staging a large change across sequential steps, run fast
  validation checks in intermediate steps and run full project verification
  together with working status and full diff at the end of the final edit step.
- Compact boundary anchors, in-memory validation & prose wrapping: When editing
  files programmatically, verify that each search anchor occurs uniquely, and
  never rewrite entire files as a single literal or paste multi-hundred-line
  existing functions or sections verbatim into `old` alongside `new` (which
  doubles output token usage); instead apply small targeted sub-hunk
  replacements or slice between short, verified-unique start and end boundary
  anchors. Validate all anchors and syntax in memory before writing any file to
  disk (so a failed check leaves the working tree untouched), and wrap prose in
  text and Markdown files at roughly 80 columns for terminal readability.
