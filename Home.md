# devin-evals

Deterministic eval harness for agent work: define graded cases (session + rubric), replay them against recorded Devin sessions, and score quality over time.

## Why it exists

"Is the agent getting better?" needs a number. Evals gives reproducible scoring over recorded sessions instead of vibes.

## Install

```bash
pipx install devin-evals
```

Requires Python 3.10+ unless noted. Linux, Personal Windows and Corporate Windows are supported; see the repo's platform READMEs for differences.

## Core commands

| Command | What it does |
|---|---|
| `devin-evals run` | replay a case set against rubric graders |
| `devin-evals list` | list eval cases |

## What it touches

**Reads:** recorded sessions (via `devin-dream` fixtures or real exports).
**Writes:** scores/reports.

## Limitations

- Scores are rubric-relative — compare trends, not absolutes.
- Pairs with `devin-dream` for labeled synthetic fixtures.

---
*Unofficial community project. Not affiliated with Cognition AI. Part of the [devin-* ecosystem](https://github.com/Icaro0310/awesome-devin).*
