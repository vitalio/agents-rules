# Description: Iterative crystallization audit of rules and instructions across their vertical hierarchy (integrity, consistency, non-redundancy) with named checks, repeated until a pass has zero findings in editing roles and run once read-only in review
- Iterative crystallization audit: After every edit step on rules, bundles, or
  `AGENTS.md`, once its diff is printed and before the next edit-and-diff,
  commit, or closure step, and read-only on the delivered diff of such changes
  before a review disposition, print an audit pass in chat across the touched
  files and their vertical hierarchy. Name three parts separately, each with
  a concrete finding or an explicit statement that there is none: integrity
  (references, descriptions, and documentation stay valid and in sync),
  consistency (no contradictions between files or layers), and
  non-redundancy (no duplicated or superfluous rules and no prompt bloat).
  - Vertical hierarchy: The hierarchy of a touched file comprises the full
    current text of the file itself (not only its diff), the bundles and
    rules that load it or are loaded with it, its counterparts on the other
    layers (core, role, adapters), every rule that acts on the same state or
    step as the change, and the project `AGENTS.md`. Read every file of the
    hierarchy in the session before printing the pass.
  - Named check: Back the conclusion of each part with the check behind it:
    the output of a command run after the last edit, or a quotation of the
    line read. A statement that there are no findings is valid only together
    with that named check.
- Separate audit passes: Print the crystallization audit as its own block,
  apart from the pre-commit diff audit or the review stages; neither pass
  stands in for the other or may be merged into the other.
- Audit loop: In editing roles, after a fix-and-diff step, print a fresh full
  pass on the new diff, never only re-run verification checks. Emit no further
  edit-and-diff, commit, or closure step until a pass with zero findings on the
  latest diff has been printed. In review, report the findings of the single
  pass as in-scope review findings that decide the review disposition.
- Pass result in final report: The final report of a session that ran
  crystallization passes carries the result of the last zero-findings pass
  (in review, of its single pass), with its named checks, and the findings of
  the earlier passes.
