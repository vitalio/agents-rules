# `agents-rules` — Encyclopedia Philosophy & Taxonomic Rules

`agents-rules` is a tool-agnostic encyclopedia of composable axioms,
operational rules, roles, language/interface bundles, and adapters for AI
agents.

## Taxonomic Design Principles

- Canonical package root: `agents/` is the single package directory for all
  exported atomic rules (`.md`) and composite bundles (`.bundle`), organized by
  logical domain subtrees.
- Law routing: Backlog tasks that change `agents/`, `.context.bundle`, or
  `AGENTS.md` use the `L*` prefix under `role=law`.
- Flat domain bundle bricks: Keep domain `.bundle` files in `agents-rules` as
  flat bricks composed directly of atomic `rule` directives (no nested `bundle`
  inside `.bundle`, except the thin package-shorthand alias bundle and the
  standalone bootstrap entrypoint bundle that precedes the root
  `.context.bundle`) so projects compose orthogonal bundles at depth 1 from
  their root `.context.bundle`.
- Abstraction promotion & category boundaries (least-specific ancestor): Place
  each rule at the highest level of the tree where it holds unconditionally.
  Keep `agents/core/` and `agents/role/` completely free of specific
  programming languages, OS/VCS commands, and external CLI tool names; route
  language rules to `agents/lang/<language>/`, CLI interface contracts to
  `agents/cli/`, external tool bindings to `agents/adapters/<tool>*`, opt-in
  platform/VCS/collaboration/release/bootstrap rules to `agents/os/`,
  `agents/vcs/`, `agents/collab/`, `agents/release/`, and `agents/bootstrap/`,
  and norms specific to the `agents-rules` catalog itself here in `AGENTS.md`.
- Composable role postures & role gating: Gate role-specific architecture,
  testing, mutation, and diff-review rules by `role` inside `.bundle` files
  (`if role=work|law`, `if role=work|review`, `if role=work|design|review`,
  etc.), keeping each operating role consolidated in a single file under
  `agents/role/<role>.md`.
- Orthogonal facets & subtree branching: Each leaf rule file (`.md`) must
  depend on a single activation condition. Never cross-multiply independent
  axes into hybrid filenames (such as `<language>-<interface>.md`). Whenever a
  concept accumulates two or more distinct facets, branch into a subdirectory
  rather than flat hyphen-prefixed sibling files (avoid naming leaf rule files
  `README.md` or `readme.md`, which the bundler reserves for directory
  documentation).
- CI catalog verification gate: Every change to `agents/`, `.context.bundle`,
  or `AGENTS.md` must pass the catalog CI validation.
- Dynamic discovery & scoped vertical catalog audit: Never list directory
  contents or static file inventories inside `AGENTS.md` or `README.md`
  (inspect the rule catalog dynamically via `context --list` and
  `context --tree`). Before proposing or editing any rule or bundle in
  `agents/`, use `context --list` to scan rule descriptions and batch-read
  related rules along the affected vertical hierarchy (`core/` <-> `role/` <->
  target `lang/*`, `cli/`, `adapters/*`, or `release/` subtree) to eliminate
  cross-layer contradictions or duplication without dumping unrelated subtrees
  into context.
