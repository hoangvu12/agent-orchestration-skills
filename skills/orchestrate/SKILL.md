---
name: orchestrate
description: "Orchestrate agents for agreed work: picks single thread, builder-verifier, lanes, best-of-n, council-of-models, reviewer-team or super-team, then loads only that pattern. Use for /orchestrate, 'how should we run this', or when a discussed plan is about to be built."
---

# Orchestrate

More agents is not better by default. Each one adds a **coordination tax**, so pick the lightest pattern that fits the work, then read only that pattern's skill.

## The map

Pick the branch that describes the work. When two fit, take the earlier one: it is lighter.

1. **Simple** (one file or a few lines, no new logic): **single thread**. Do it yourself, now. Load nothing else.
2. **Medium** (several files, real logic, one area): **builder-verifier**.
3. **Independent parts** (disjoint folders, a contract you can fix up front, no ordering between them): **lanes**.
4. **Difficult, with an automatic check** (tests, an eval or a benchmark decide success): **best-of-n**.
5. **Difficult and open-ended**, a design no test can settle (architecture, data model, API shape, naming, visuals): **council-of-models**.
6. **Anything else**: **builder-verifier**.

Then the add-on: **is it a large change** (many files, risky, user-facing)? If yes, run **reviewer-team** after the build. If it is large, spans several parts **and** has open design questions, run **super-team** in place of all of the above: it chains council-of-models, builder-verifier (in lanes where the parts split) and reviewer-team.

Every pattern hands work to agents with the handoff brief (`brief.md` beside this file): the user's exact words, then your context.

| Pattern | Skill file, relative to this file | Rough cost |
| --- | --- | --- |
| single thread | none | 1 agent |
| builder-verifier | `../builder-verifier/SKILL.md` | 2 to 4 runs |
| lanes | `../lanes/SKILL.md` | 1 per lane + verifier |
| best-of-n | `../best-of-n/SKILL.md` | N + verifier |
| council-of-models | `../council-of-models/SKILL.md` | 6 runs per round |
| reviewer-team | `../reviewer-team/SKILL.md` | 3 to 4 per round |
| super-team | `../super-team/SKILL.md` | all of the above |

Close calls: a sequential task that could be split stays with **builder-verifier**. A design you could test with a prototype goes to **best-of-n** with the prototype's check. The user naming a pattern overrides the map.

## Steps

1. Restate the task in one line and answer the map questions in one line each. Name the pattern and its rough cost.
2. If the pattern is **single thread**, do the work and stop here.
3. If it is **super-team**, tell the user the pick and the cost and wait for a go. Any other pattern starts at once.
4. Read that pattern's skill file from the table in full, plus `brief.md` beside this file, and follow them for the rest of the task.

Done when: the chosen pattern's skill reports its result.
