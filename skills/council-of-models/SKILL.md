---
name: council-of-models
description: "Models from three providers each propose a design, then blind-vote on all proposals; synthesize the winner. For open-ended design and architecture no test can settle."
disable-model-invocation: true
---

# Council of models

Models from different providers have different blind spots. When each one proposes, and then judges the others' proposals **without knowing who wrote them**, the blind spots cancel out. Use it before code: architecture, data models, APIs, naming, a logo, a plan. When a test can decide the winner, the **best-of-n** skill is cheaper and surer.

It generates options and chooses between them; reviewing a finished change is the **reviewer-team** skill.

## 1. Frame

1. Write the question as one decision: "the storage design for X", not "build X".
2. Write a rubric of 3 to 5 criteria the user cares about, from their words. The voters score against it.
3. Pick three members from three providers: a panel per the handoff brief. If a member can't run, tell the user which and why, and ask before running with two.

Done when: the question, the rubric and three reachable members are fixed.

## 2. Propose

Start all three in parallel, read-only, each with a handoff brief (`../orchestrate/brief.md`). `Your part`: "Propose one design for the question. Give the design, the two strongest alternatives you rejected and why, and its main risk. Keep it to what a voter needs to compare it with two others." Members do not see the rubric, so they design for the request, not the score.

Done when: three proposals are in (two if one dropped out; say so).

## 3. Blind vote

1. Strip anything that names a model or vendor, put the proposals in a random order, and label them A, B and C. Keep the mapping to yourself.
2. Send each member all proposals and the rubric, fresh context, with `Your part`: "Score every proposal 1 to 10 on each rubric criterion with one line of reasoning per score. Then rank them, and name the single best idea in each proposal that the others lack." Members may score their own proposal unknowingly; that is fine.
3. Tally total scores and ranks.

Done when: three ballots are in and tallied.

## 4. Decide

- A clear winner (ranked first by at least two members): take it as the base and fold in the best ideas the ballots named from the others, by hand, so the design stays coherent.
- A split vote: read the reasoning behind the split. It usually means the rubric missed a trade-off. Show the user the trade-off and the two leading proposals, and let them pick.
- The proposals all agree: say so. Strong agreement needs no synthesis.

Optional round 2, for taste-heavy work (visuals, naming, API feel): send the synthesis back to all three as the new starting point and run steps 2 to 4 once more. Stop after round 2 unless the user asks for more.

## Output

A decision note: the question, the rubric, a table of proposals (label, one-line summary, scores, ranks), the mapping from labels to models, the chosen design with the grafted ideas and where each came from, and the open risks. Hand it to the build as `Context from the lead`.
