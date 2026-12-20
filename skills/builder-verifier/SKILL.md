---
name: builder-verifier
description: "Build, then have a fresh read-only agent prove the result works before you call it done. For medium tasks."
disable-model-invocation: true
---

# Builder + verifier

The agent that built something is the worst judge of it: it remembers what it meant to do and reads that into what it did. A verifier with **fresh context** sees only the request and the artifact.

## 1. Build

Build the task yourself, or hand it to a builder subagent with a handoff brief (`../orchestrate/brief.md`). Before you start, write down the **done criteria**: the checks that would prove the request is met (tests, a command's output, a page that renders, numbers that match a source). Derive them from the user's words, not from your plan.

Done when: the builder says the work is complete and the done criteria are written.

## 2. Verify

Start one fresh, read-only verifier with a verbatim brief whose `Your part` is:

> Read-only verifier. Prove whether the change meets the user's request. Run the done criteria and anything else the request implies, against the real artifact (not "it compiles", not a reading of the code). For each check, report the command, its output, and pass or fail. End with `PASS`, `ISSUES` (list every issue you can prove) or `BLOCKED` (what stopped you). Change no files.

Give it the done criteria, the diff or artifact path, and how to run the project. Leave out the builder's reasoning and its claims of success: the verifier judges the artifact.

Model: a strong model at high effort. A verifier on another model family than the builder catches more.

Done when: the verifier returns `PASS`, `ISSUES` or `BLOCKED` with evidence.

## 3. Fix and re-verify

- `PASS`: rerun one of its commands yourself to confirm, then report done.
- `ISSUES`: check each issue against the code. Fix the real ones (or send a fresh builder the original brief plus the verifier's report), then start a **new** fresh verifier. Never ask the same verifier again; it now shares the builder's story.
- `BLOCKED`: clear the blocker (missing env, wrong command) and verify again.

Stop after 3 verify rounds and report what is still failing, with the verifier's evidence.

## Combining

- A large change: follow with the **reviewer-team** skill.
