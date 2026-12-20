# Handoff brief

The format for every handoff in the orchestration skills.

Every hop that retells the user's request loses meaning: a manager agent's summary is a guess at what the user meant, and the worker builds the guess. This is the **middle manager problem**. The cure is to pass the user's own words through untouched and keep your additions visibly separate.

Use this format for every handoff: a subagent, a CLI agent in another Harness, a worker in a worktree, another bot.

## The brief

Write the brief in this order, under these headings:

```markdown
## The user's words (verbatim)
> <every user message that sets or changes this task, quoted exactly, oldest first>
> <later corrections included, each as its own quote>

## Context from the lead
<what the discussion settled that the quotes don't say: decisions, rejected options, paths, constraints>

## Your part
<this worker's role, slice or focus; what it owns and what it must leave alone>

## Done when
<a checkable completion criterion and what to report back>
```

Rules for each section:

- **The user's words.** Copy text exactly, typos and slang included. Quote voice notes from their transcript. When a message only partly bears on the task, quote it whole anyway; trimming is paraphrase by deletion. When the thread is long, quote the messages that set the task and every correction, and give the path of a file holding the full thread.
- **Context from the lead.** This is where your understanding goes, labelled as yours. A quoted "do the thing we discussed" is useless to a fresh worker without it, so write the decisions out.
- **Your part.** One role per worker. Name the files or folders it owns when it writes.
- **Done when.** Say what it returns: a diff on its branch, a report with `PASS`, `ISSUES` or `BLOCKED` and evidence, a scored list.

Close every brief with: "If the lead's context conflicts with the user's words, follow the user's words and report the conflict."

## Many workers

Write the user's words once to a file (`<task-folder>/brief.md`) and point every worker at it, so all of them read the same quote. Only `Your part` and `Done when` differ between workers.

## Starting a worker

Start fresh: a new subagent with an empty context, never one that already worked on the task, unless it holds state that is costly to move (a checkout with uncommitted work, a running process).

- **Subagent tool**: one call per worker, all in one message when they run in parallel, in the background when your harness allows.
- **Models**: one worker or a verifier runs on a strong model at high effort. A **panel** (council members, reviewers, mixed best-of-n attempts) takes one model from each of three providers: the panel models your instructions name, else the strongest model you can reach from each. If a panel model can't run, tell the user which and why, and ask before running the panel with fewer providers.
- **Another model family**: run its CLI in print mode with the brief and read the output back (`claude -p "<brief>"`, `codex exec "<brief>"`, or the command your instructions give). Check `--help` for the read-only flag.

## Worktrees

A worker that writes gets its own git worktree, so parallel edits never collide. Use your worktree tooling where you have one (a worktree skill, your harness's worktree option); otherwise:

- Create: `git worktree add ../<repo>-<name> -b agent/<name> <base>`. Give it its own port and database when it runs a server.
- Remove, once its branch is merged or thrown away: stop anything running in it, then `git worktree remove ../<repo>-<name>` and `git branch -d agent/<name>`. On Windows, delete links inside the worktree that point outside it first: `git worktree remove` follows junctions and deletes their targets. When git refuses over uncommitted changes or unmerged commits, show the user what would be lost and ask before forcing.
- **Read-only roles** (verifier, reviewer, judge): say "read-only: read, run checks and report; change no files" in `Your part`, and use a read-only mode where the tool has one.

## Reporting back to the user

When you relay a worker's result, keep its evidence (commands, output, quotes) and mark your own judgment as yours.
