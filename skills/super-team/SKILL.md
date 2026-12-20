---
name: super-team
description: "The full pipeline for a big build: verbatim brief, council of models for design, builder plus fresh verifier (in lanes where parts split), then a reviewer team looping until no blocking findings."
disable-model-invocation: true
---

# Super team

Every stage here has research behind it; the whole pipeline does not, and it is the most expensive way to work. Use it for builds that are large, span several parts, and have open design questions. For anything smaller, the **orchestrate** skill picks a lighter pattern.

## 0. Brief

Write the user's words, verbatim, to `<task-folder>/brief.md`, plus the decisions the discussion settled under `Context from the lead`, per the handoff brief (`../orchestrate/brief.md`). Every agent in every stage gets a pointer to this file. You are the lead: you pass the user's words, never your retelling of them.

Done when: `brief.md` exists and holds every user message that sets or changes the task.

## 1. Design

Run the **council-of-models** skill (`../council-of-models/SKILL.md`) on the open design questions, one decision at a time. Skip a question the discussion already settled.

Show the user the decision note and wait for their go, unless they said to run without stopping. Add the chosen design to `brief.md` under `Context from the lead`.

Done when: every open design question has a decision the user accepted or that ran unattended.

## 2. Build and check

Run the **builder-verifier** skill (`../builder-verifier/SKILL.md`). When the parts pass the independence test in the **lanes** skill (`../lanes/SKILL.md`), build them as lanes; the merged whole then gets the fresh verifier.

Done when: the merged build has a `PASS` from a fresh verifier.

## 3. Review loop

Run the **reviewer-team** skill (`../reviewer-team/SKILL.md`) on the merged build. Each round of blocking fixes goes back through a fresh verifier before the next review round. Stop when no blocking findings remain, or after 3 rounds.

Done when: no blocking findings remain, or 3 rounds have run and the open ones are listed.

## Report

The design decision and its vote, the lanes or single build, each verifier verdict, the reviewer rounds with scores, what is still open, and roughly how many agent runs it took.
