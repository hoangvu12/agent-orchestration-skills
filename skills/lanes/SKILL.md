---
name: lanes
description: "Split work into independent lanes (front end, back end, docs) that parallel agents build at once, then merge. Only for work that truly splits."
disable-model-invocation: true
---

# Lanes

Parallel agents speed up work whose parts are **independent**, and slow down work whose parts are **sequential**: foundation, then walls, then roof. Each extra agent adds a **coordination tax** (merging, conflicts, contract drift), which pays off only when the lanes never touch.

## 1. Test independence

Write each candidate lane with the paths it owns. Every lane must pass all four:

- **Disjoint files**: no two lanes edit the same file. Shared generated files (lockfiles, schema dumps) go to one lane or the merge step.
- **No ordering**: no lane needs another lane's output to start. A shared contract (API shape, types, file format) is fixed **before** fan-out, by you.
- **No shared mutable state**: separate ports, databases and caches.
- **Own check**: each lane can prove itself on its own (its tests, its build).

A lane that fails a test merges into its neighbour. If fewer than two lanes survive, run a single builder with the **builder-verifier** skill instead and say why.

Done when: every lane has owned paths, the contract is written, and each passed all four tests.

## 2. Pick the route

Two to four lanes; more lanes rarely pay their tax. When the parts form a graph (some lanes wait on others), run the ready ones first and start the rest as their blockers merge.

## 3. Fan out

1. Create the integration branch `integrate/<task>` from the current branch. On it, do the blocking first steps yourself: the shared contract, the scaffolding, anything every lane depends on. Commit them.
2. Create one worktree per lane from it: a worktree per the handoff brief, with `integrate/<task>` as the base.
3. Start one builder per lane in parallel, each with a handoff brief (`../orchestrate/brief.md`): the user's words, the contract, its owned paths, "edit only your owned paths; if you need a change outside them, stop and report it", and its own check plus "commit on your branch" as `Done when`.

Done when: every lane reports done with its check passing, or reports a blocker.

## 4. Merge and verify

1. Merge the lane branches one at a time into `integrate/<task>`, running the project's check after each merge.
2. A lane that needed edits outside its paths, or a contract change, means the split was wrong for that part: finish that part serially yourself.
3. Run the **builder-verifier** skill's step 2 on the merged result: one fresh verifier for the whole, since lane checks never cover how the lanes fit together.
4. Remove the lane worktrees per the handoff brief.

Report: the lanes and their owned paths, what merged cleanly, what had to go serial, and the verifier's verdict.
