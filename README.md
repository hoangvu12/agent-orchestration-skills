# Agent orchestration skills

Skills that help a coding agent decide how many agents a task needs and how to run them. A router, `orchestrate`, picks the lightest pattern that fits the work, then loads only that pattern's skill.

Based on the video [**7 agent orchestration patterns backed by research**](https://www.youtube.com/watch?v=IA6tr2Vq-3s) by [CS Dojo](https://www.youtube.com/@CSDojo). The patterns and the ideas behind them come from that video. This repo turns them into skills an agent can follow.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add hoangvu12/agent-orchestration-skills
```

Add `-g` to install for your user instead of the current project, and `-a claude-code` (or `codex`, `cursor`, ...) to pick the agent. Install all seven skills together: `orchestrate` reads each pattern skill from the folder next to its own.

## Use

Type `/orchestrate`, or ask "how should we run this?" once a plan is agreed. The agent states the task in one line, names the pattern and its rough cost, and starts. It waits for your go only before `super-team`. You can also name a pattern yourself (`/best-of-n`).

| Pattern | When | Rough cost |
| --- | --- | --- |
| single thread | One file or a few lines, no new logic | 1 agent |
| `builder-verifier` | Several files and real logic in one area. A fresh, read-only verifier proves the result works | 2 to 4 runs |
| `lanes` | Independent parts (disjoint folders, a contract you can fix up front) built in parallel worktrees | 1 per lane + verifier |
| `best-of-n` | A hard problem with an automatic check: N attempts, and the check keeps the best | N + verifier |
| `council-of-models` | Open-ended design no test can settle: three providers propose, then blind-vote | 6 runs per round |
| `reviewer-team` | An add-on after a large build: one focus per reviewer, then fix and re-review | 3 to 4 per round |
| `super-team` | Large, multi-part work with open design questions: council, then build and verify, then review | all of the above |

Every pattern hands work to other agents with the same brief (`skills/orchestrate/brief.md`). It quotes the user's own messages first, word for word, and puts the lead's context after them, so a worker builds what you asked for and not the lead's retelling of it.

## Models

Council members, reviewers and mixed best-of-n attempts form a **panel**: one model from each of three providers, because different providers have different blind spots. Tell your agent which models to use in your `AGENTS.md` or `CLAUDE.md`, for example:

```markdown
A panel in the orchestration skills takes Claude Opus, GPT and Gemini.
Run the ones outside your harness from the shell: `codex exec "<brief>"`, `gemini -p "<brief>"`.
```

If you name no models, the agent uses the strongest model it can reach from each provider. If a panel model can't run, it asks before going ahead with fewer providers.

## Credits

- Patterns: [7 agent orchestration patterns backed by research](https://www.youtube.com/watch?v=IA6tr2Vq-3s), CS Dojo.

## License

[MIT](LICENSE)
