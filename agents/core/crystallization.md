# Description: Iterative crystallization audit of rules and instructions (integrity, consistency, non-redundancy) repeated until a pass has zero findings
- Iterative crystallization audit: After every edit to rules, bundles, or
  `AGENTS.md` — and before emitting any commit or task-closure step — write an
  explicit audit pass in chat across the touched files and their vertical
  hierarchy, checking integrity (references, descriptions, and documentation
  stay valid and in sync), consistency (no contradictions between files or
  layers), and non-redundancy (no duplicated or superfluous rules and no
  prompt bloat).
- Audit loop: After a fix-and-diff step, run a fresh full audit pass on the
  new diff, never only re-run verification checks, and repeat until a full
  pass converges with zero findings.
