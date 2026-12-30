# agents-rules

Open encyclopedia and taxonomic catalog of composable AI agent axioms
(`agents/core/`), operating roles (`agents/role/`), language subtrees
(`agents/lang/`), CLI interface rules (`agents/cli/`), tool adapters
(`agents/adapters/`), and composite bundles (`agents/**/*.bundle`).

## Usage in `.context.bundle`

```text
bundle vitalio/agents-rules:core
bundle vitalio/agents-rules:lang/python py_min=3.9
bundle vitalio/agents-rules:cli
bundle vitalio/agents-rules:adapters/todo-md
bundle vitalio/agents-rules:release single_file_build=1
rule vitalio/agents-rules:collab/commits
rule vitalio/agents-rules:collab/docs

file AGENTS.md
```

For infrastructure, documentation, or local single-role repositories without
multi-role review gates or software-engineering module/test rules:

```text
bundle vitalio/agents-rules:core code=0
bundle vitalio/agents-rules:adapters/todo-md-lite
rule vitalio/agents-rules:collab/commits
rule vitalio/agents-rules:collab/docs

file AGENTS.md
```

For pure multi-repository orchestrator repositories without in-repo application
code or release tags:

```text
bundle vitalio/agents-rules:core code=0
bundle vitalio/agents-rules:orchestrator
bundle vitalio/agents-rules:adapters/todo-md done_target=DONE
rule vitalio/agents-rules:collab/commits
rule vitalio/agents-rules:collab/docs

file AGENTS.md
cmd todo --projects
cmd git status -sb
```

Activate any operating role (`bootstrap`, `design`, `plan`, `work`, `review`,
`law`) on demand via `role=<name>` (`bootstrap` through
`bootstrap/bootstrap.bundle`) or automatically through `adapters/todo-md`:

```bash
todo <ID> -B | context | run
todo REVIEW -B | context | run
context role=law | run
context --list
```

## Operating Roles

Roles set the session posture and gate architecture, testing, editing, and
diff-review rules across `core`, language/interface bundles (`lang/*`, `cli`),
and `adapters/*`. Set a role explicitly (`context role=<name>`) or let
`adapters/todo-md` derive it from task prefix and status:

- `bootstrap` (Bootstrapper) — interview-first project initialization that
  creates the missing minimal `.context.bundle`, `AGENTS.md`, and `TODO.md`
  without overwriting existing files and records the design and legislative
  follow-up tasks (selected by `bootstrap/bootstrap.bundle`).
- `design` (Designer) — concept exploration, module boundaries, data and
  interface contracts, trade-off evaluation, and design/ADR persistence without
  modifying project deliverables (auto-selected for `D*` tasks).
- `plan` (Planner) — workspace analysis, backlog triage, architectural-seam
  task decomposition, cohesive consolidation, role routing, and
  dependency-chain wiring without modifying project deliverables (auto-selected
  for non-`D*` `NEW`, `QUESTION`, and `HOLD` tasks, including `L*` tasks, and
  for piped backlog views such as `todo -B | context | run`).
- `work` (Worker) — focused, low-chatter root-cause delivery, offline unit
  testing, and 5-point pre-commit code audit strictly within agreed task scope
  (auto-selected for `WIP` and `NEXT` deliverable tasks).
- `review` (Reviewer) — two-stage objective compliance gate, holistic
  project/rule drift auditing, and principal-level code/test evaluation without
  modifying project deliverables (auto-selected for `REVIEW` tasks and
  `todo REVIEW -B | context | run`).
- `law` (Legislative Counsel) — authoring, auditing, refactoring, and
  tailoring agent rules, bundles, and `AGENTS.md` instructions, including
  shipped rule and bundle files, without modifying code, tests, or
  documentation beyond syncing the documentation that describes the changed
  rules (auto-selected for `WIP` and `NEXT` `L*`
  tasks; loads `vitalio/context-bundle:bundle`).

`bootstrap`, `design`, `plan`, and `law` act as advisors (`core/advisor`):
they change the backlog or rule files only on the user's explicit instruction
to record specific content, never after plain discussion.

## Bundle Parameters

Pass parameters inline on `bundle` directives in `.context.bundle` or as
`key=val` arguments to `context` (run `context --list` to inspect active
defaults dynamically):

- `.os` (`core`, `default` engine builtin) — target operating system rules
  (`linux`, `macos`); auto-detected by `context`.
- `.vcs` (`core`, `default` engine builtin) — version control workflow rules
  (`git`, `cvs`); auto-detected by `context`.
- `.piped` (`adapters/todo-md` engine builtin) — set to `1` by `context` when
  piped `stdin` carries prompt text or prompt fragments (defaults piped backlog
  views to `role=plan`).
- `.workdir` (`adapters/todo-md` engine builtin) — canonical resolved target
  `Workdir` path (binds `{{cmd:todo}} -C {{todo_md.dir}}` when `todo_md.dir`
  differs from `.workdir`).
- `.dir` (engine builtin) — canonical resolved directory containing the root
  `.context.bundle`.
- `lang` (`core`, `default`, default `English`) — target language for code,
  commands, comments, output strings, project files, documentation, and commit
  messages.
- `chat_lang` (`core`, `default`, default `the language the user writes in`) —
  target language for chat prose to the user.
- `chat_date_fmt` (`core`, `default`, default `DD/MM/YYYY`) — date format used
  when formatting dates to the user in chat.
- `code` (`core`, `default`, default `1`) — set `code=0` to omit software
  architecture (`core/architecture`) and mirrored unit-test (`core/testing`)
  rules in non-code repositories while keeping `core/edit` and
  `core/diff-review` active.
- `py_min` (`lang/python`, default `3.9`) — minimum target Python version
  injected into type-annotation and syntax rules.
- `stdlib_only` (`lang/python`, default `1`) — set `stdlib_only=0` to omit
  the standard-library-only dependency constraint.
- `single_file_build` (`release`, default `0`) — set `single_file_build=1` to
  enable single-file executable build and verification rules.
- `lifecycle` (`cli`, default `1`) — set `lifecycle=0` to omit the standalone
  CLI self-update (`--update [--check | --force]`), uninstallation
  (`--uninstall [--purge]`), and `install.sh` lifecycle contract.
- `readme` (`cli`, default `1`) — set `readme=0` to omit the standalone CLI
  `README.md` reference layout requirement.
- `cmd` (`adapters/todo-md`, `adapters/todo-md-lite`, default
  `{{todo_md.cmd:todo}}`, or `{{todo_md.cmd:todo}} -C {{todo_md.dir}}` when
  `todo_md.dir` differs from `.workdir`) — command prefix substituted into
  `{{cmd:todo}}` rule templates.
- `done_target` (`adapters/todo-md` default `REVIEW`, `adapters/todo-md-lite`
  default `DONE`) — target status for completed `role=work` and `role=law`
  tasks (`REVIEW` or `DONE`).
- `review_mode` (`adapters/todo-md`, default `auto`) — review disposition mode
  (`auto` executes `todo` mutations immediately after the two-stage audit;
  `confirm` presents findings and waits for user confirmation first).
- `review_diff` (`adapters/todo-md`, default `auto`) — preloaded VCS diff mode
  in `role=review` (`auto` preloads bounded diffs and task commit patches;
  `stat` preloads `--stat` or status summaries only; `full` disables token
  truncation by rebinding `review_max_tokens=0`; `none` disables review diff
  preloading).
- `review_max_tokens` (`adapters/todo-md`, default `16000`, or `0` when
  `review_diff=full` unless explicitly overridden) — per-command `max_tokens`
  cap applied to preloaded VCS diff and log commands in `role=review` (`0` =
  unlimited; empty `git diff` output is omitted via `nonempty=1`).
- `vcs_mode` (`adapters/todo-md`, `adapters/todo-md-lite`, role- and VCS-aware
  default: `tree` on CVS in `role=work` and `role=law`, `push` when
  `done_target=DONE` in `role=work` or `role=law` under `adapters/todo-md` or
  on Git in `role=review`, `commit` otherwise; explicit `vcs_mode` overrides
  are preserved) — VCS handoff authority (`tree`, `commit`, or `push`).

Both todo-md adapters export the effective handoff values as session headers:
`Done-Target` and `Vcs-Mode` in `role=work` and `role=law`, and `Review-Mode`
and `Vcs-Mode` in `role=review` (`adapters/todo-md` only).

## Taxonomic Structure

- `agents/core.bundle` (`agents/default.bundle`) — foundational flat bundle of
  universal axioms, POSIX OS (`linux`, `macos`) and VCS (`git`, `cvs`) rules,
  active operating role posture, modular architecture and test-suite
  invariants, role-gated advisor, editing, and diff-review rules, and
  `vitalio/context-bundle:bundle` when `role=law`.
- `agents/core/` — universal axioms, modular architecture, test-suite
  invariants, advisor posture, crystallization audit, `AGENTS.md` authoring
  criteria, and editing/diff-review rules.
- `agents/role/` — unified operating roles (`bootstrap`, `design`, `plan`,
  `work`, `review`, `law`) activated via `role=<name>`.
- `agents/lang/` — language- and runtime-specific bundles and rules
  (`lang/python/python.bundle`).
- `agents/cli/` — command-line interface contracts (`cli/cli.bundle`).
- `agents/adapters/` — tool-to-role adapter bundles and lifecycle rules
  (`adapters/todo-md.bundle`, `adapters/todo-md-lite.bundle`).
- `agents/collab/`, `agents/os/`, `agents/vcs/`, `agents/release/`,
  `agents/bootstrap/` — opt-in repository and multi-repository collaboration
  conventions (`collab/commits.md`, `collab/docs.md`, `collab/multi-repo/`),
  POSIX platform, version control, release (`release.bundle`), repository
  bootstrap (`bootstrap.bundle`, including `vitalio/todo-md` and
  `vitalio/context-bundle:bundle`), and multi-repo orchestration
  (`orchestrator.bundle`) rules.

## License

[MIT](LICENSE) © 2026 [vitalio](https://github.com/vitalio)
