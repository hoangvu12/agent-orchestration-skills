---
name: best-of-n
description: "Run N independent attempts at a hard problem in parallel and keep the one an automatic check scores best. Strongest when tests or an eval decide the winner."
disable-model-invocation: true
---

# Best of N

"Revert, try again" done in parallel: N agents explore different routes to the same goal, and a **deterministic check** picks the winner. The check is the whole pattern. With it, best of N is strong. Without it, someone has to judge, and the **council-of-models** skill (blind votes) fits better.

## 1. Freeze the check

Write or find the command that scores an attempt: a test suite, an eval script, a benchmark, a game played against a reference engine. It must:

- give a number or a pass count, the same way every run (median of several samples when timing is involved);
- fail on the current code for the reason the user cares about (a check that already passes cannot pick a winner);
- stay read-only to the attempts: you own it.

Done when: the check runs, prints its score for the baseline, and is committed.

## 2. Fan out

1. Choose N: 3 by default, up to 5 for a wide search space. Repeat one model when the work is mostly generation; mix families (a panel, per the handoff brief) when the approach itself is in doubt.
2. One worktree per attempt, named `attempt-<n>`, per the handoff brief.
3. Start all attempts in parallel with the same handoff brief (`../orchestrate/brief.md`), plus the check command, "the check scores your attempt and is read-only to you" and "commit your attempt on your branch". To widen the search, give each attempt a different direction to try first in `Your part`, and say so in the report.

Done when: every attempt finishes or drops out. Proceed with the rest and note any dropout.

## 3. Score and keep the winner

1. Run the frozen check yourself in each worktree. Use your own runs, never an attempt's reported score.
2. Keep the top scorer as it is. On a tie, keep the smaller diff.
3. If no attempt beats the baseline, merge nothing and report each attempt's score and approach.
4. Run the **builder-verifier** skill's step 2 on the winner: the check measures one thing, and the verifier covers the rest of the request.
5. Merge the winner's branch. Remove the losing worktrees and branches per the handoff brief.

Report: the check, the baseline score, a table of attempts (approach, score), the winner and why, and the verifier's verdict.
