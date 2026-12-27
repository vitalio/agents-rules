# Description: Iterative crystallization audit of rules and instructions (integrity, consistency, non-redundancy) repeated until a pass has zero findings
- Iterative crystallization audit: After every edit step on rules, bundles, or
  `AGENTS.md`, once its diff is printed and before the next edit-and-diff,
  commit, or closure step, print an audit pass in chat across the touched
  files and their vertical hierarchy. Name three parts separately, each with
  a concrete finding or an explicit statement that there is none: integrity
  (references, descriptions, and documentation stay valid and in sync),
  consistency (no contradictions between files or layers), and
  non-redundancy (no duplicated or superfluous rules and no prompt bloat).
- Separate audit passes: Print the crystallization audit as its own block,
  apart from the pre-commit diff audit; neither pass stands in for the other
  or may be merged into the other.
- Audit loop: After a fix-and-diff step, print a fresh full pass on the new
  diff, never only re-run verification checks. Emit no further edit-and-diff,
  commit, or closure step until a pass with zero findings on the latest diff
  has been printed.
