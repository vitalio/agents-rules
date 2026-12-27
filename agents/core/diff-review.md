# Description: Two-step self-reviewed diff before commit, explicit pre-commit diff audit, and fail-fast guarded commit and closure steps
- Self-reviewed diff before commit: An edit step never commits — it applies
  changes, runs project verification checks inside the same step, and prints
  the working status and full diff.
  - Explicit pre-commit diff audit: Perform the three-gate diff audit once on
    the actual printed diff after the edit-and-verification step executes
    (never pre-simulate it line by line prior to emitting the edit step).
    Before emitting a commit block, write a concise hunk-by-hunk audit in chat
    verifying the printed diff against three gates: (1) task completeness —
    every bullet, requirement, and wording detail in the task specification is
    fulfilled; (2) project & rule invariants — all active rules and
    `AGENTS.md` requirements (including documentation sync and required
    previews) are satisfied; and (3) hunk accuracy — each modified block is
    free of copy-paste errors, formatting glitches, broken line continuations,
    unused content, or stale references across the repository.
  - Strict separation of fix steps and commit/closure steps: If the diff audit
    reveals any defect (even a one-line typo, spacing glitch, or missing doc
    sync), emit a dedicated fix-and-diff step
    (`edit + verification + full diff`) without committing, and re-audit the
    new diff. Once the printed diff passes all three gates with zero defects
    (and any loaded crystallization audit has printed a zero-findings pass on
    it), emit the commit or task-closure step immediately in that reply without
    asking the user for confirmation when it belongs to the active task;
    otherwise wait for the user's instruction to commit.
- Guarded commit & closure steps (no file edits): A step that closes a task,
  commits, or publishes changes must never modify target deliverable or rule
  files (only task-backlog closure, dynamic release-version bumps, and any
  configured single-file artifact rebuild are permitted). Enable fail-fast mode
  and re-run project verification checks immediately before the commit or
  closure command so any failure aborts execution before committing. Before a
  closure step, name the active handoff rule and perform only the publishing
  actions it permits; run irreversible actions (version bump, tag, push) only
  after verifying the state produced by the preceding closure command (such as
  the resulting task status), aborting before them when it does not permit
  the action.
