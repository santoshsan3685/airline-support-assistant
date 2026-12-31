# Roadmap

These milestones are **proposed** and need approval. Only one is worked on at a time, with a review before the next. Status is tracked in [PROGRESS.md](PROGRESS.md).

| Milestone | Goal | Main output |
| --- | --- | --- |
| A01-00 | Project foundation and assignment review | Repository structure, [assignment review](ASSIGNMENT_REVIEW.md), roadmap |
| A01-01 | Environment and evaluation design | Pinned dependencies, test emails, scoring rubric, results format |
| A01-02 | Prototype and prompt baseline | Working reply function; baseline and improved prompt scores |
| A01-03 | Challenge 1: multilingual token cost | Cost by language, language rule, monthly forecast |
| A01-04 | Challenge 2: policy and escalation | Escalation rule with before and after results |
| A01-05 | Challenge 3: context window | Tested trimming function that always keeps the policy |
| A01-06 | Challenge 4: model comparison | Accuracy, latency and cost for four setups |
| A01-07 | Launch recommendation and publication | Launch memo, `results.csv`, final README and security check |

## Order and dependencies

- A01-01 comes first so that every later result uses the same rubric and settings.
- A01-03 to A01-06 follow the assignment order, because each adds to the system prompt.
- A01-07 recalculates the A01-03 forecast with the final prompt before any launch decision.

## Completion rules for every milestone

- Results come from recorded runs, with the model, settings, hardware and date.
- Measured and estimated values are labelled.
- No course material, credentials or real customer data is tracked by Git.
- Work stops for review before any commit or push.
