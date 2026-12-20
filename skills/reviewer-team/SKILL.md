---
name: reviewer-team
description: "Three or four read-only reviewers, each owning one focus (UX, simplicity, edge cases, security...), review a large change; merge, fix blocking findings, re-review."
disable-model-invocation: true
---

# Reviewer team

A reviewer told to look for everything finds the obvious things. A reviewer who owns one **focus** finds more within it, in human code inspections and with AI judges alike. So: several reviewers, one focus each, no overlap.

## 1. Pick the focuses

Choose 3 or 4 focuses for this artifact. Start from **UX, simplicity, edge cases, security** and swap any that don't apply for one that does:

- **Correctness of data**: numbers, units, joins, migrations
- **Performance**: hot paths, queries, bundle size
- **Spec fidelity**: did it do what the user asked, all of it, nothing extra
- **Standards**: this repo's documented rules
- **Accessibility**, **API design**, **docs**, **tests that test behaviour**

Write one line per focus saying what is in and out of it.

Done when: 3 or 4 focuses with no overlap, each with its line.

## 2. Review

Start one fresh, read-only reviewer per focus in parallel, each with a handoff brief (`../orchestrate/brief.md`), the diff or artifact, and `Your part`:

> Read-only reviewer for <focus> only: <its line>. Leave every other focus to the other reviewers. Report each finding with the file and line, what is wrong, why it matters to the user's request, and a severity: `blocking` (breaks the request or ships a real risk) or `polish`. Prove a finding with a run where you can. Score the change 1 to 10 for your focus. No findings is a valid result. Change no files.

Run the reviewers as a panel per the handoff brief, spread across three providers.

Done when: every reviewer has returned its findings and score.

## 3. Merge

1. Check every finding against the code yourself. Drop what doesn't hold and note why.
2. Merge findings that share a root cause, and keep the focus that found each one.
3. Sort: `blocking` first. A `polish` finding that goes beyond the user's request is listed for the user, not fixed.

## 4. Fix and loop

Fix the blocking findings (yourself, or a fresh builder with the original brief plus the findings). Then re-review with fresh reviewers for **only the focuses that had blocking findings**. Stop when no blocking findings remain, or after 3 rounds; report anything still open.

## Output

A table of focuses with scores per round, the blocking findings and how each was fixed, the polish findings left for the user, and what was dropped and why.
