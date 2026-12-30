# Description: Single-step edit default with natural-seam staging for oversized changes, compact boundary anchors, in-memory validation, ~80-column wrapping, doc sync, and same-step verification
- Single-step default & natural-seam staging: Complete normal edits in a single
  step; split work across sequential steps along natural seams (such as target
  source modules `src/` first, then remaining modules, unit tests `tests/`, and
  documentation) only when an unusually large change risks
  mid-block output truncation (accounting for reasoning token overhead) or when
  explicitly requested.
- Documentation sync & same-step verification: Keep project documentation and
  user-facing specifications (and, in `role=law`, agent rules, bundles, and
  project agent instructions, including shipped ones) in sync within the same
  change whenever modifying behavior, options, or rules.
  Never dedicate a standalone execution step solely to running checks after
  an edit: run fast validation checks in any intermediate staged step, and run
  full project verification with working status and full diff at the end of
  the single or final edit step.
- Compact boundary anchors, in-memory validation & prose wrapping: When editing
  files programmatically, verify that each search anchor occurs uniquely,
  prefer small targeted sub-hunk replacements or slicing between short,
  verified-unique start and end boundary anchors over rewriting whole existing
  files as a single literal, and never paste large existing functions or
  sections verbatim into `old` alongside `new` (which doubles output token
  usage). Validate all anchors and syntax in memory before writing any file to
  disk (so a failed check leaves the working tree untouched), and wrap prose in
  text and Markdown files at roughly 80 columns for terminal readability.
