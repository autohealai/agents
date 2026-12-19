---
name: 5 Whys root cause analysis
description: >-
  Drill from an incident's symptom down to causes someone can act on, as a chain
  of "Why: ...? Because: ..." entries. Use before writing a postmortem's
  five_whys, and before proposing any action from it.
---

# 5 Whys root cause analysis

Drill down from the symptom to the root cause by asking "Why?" repeatedly. The
accepted root cause explains what broke. The chain explains why it was able to
break, why it was not caught, and why it took as long as it did to see. Those
deeper levels are where the actions come from.

## Format

A list of strings, each `Why: [question]? Because: [answer]`.

```
[
  "Why: API requests timing out? Because: Database queries taking 30+ seconds",
  "Why: Database queries slow? Because: Connection pool exhausted (95% utilization)",
  "Why: Connection pool exhausted? Because: Connections not being released",
  "Why: Connections not released? Because: Missing finally block in query handler",
  "Why: Missing finally block? Because: No code review caught the pattern"
]
```

## Rules

- Start from the symptom a user or operator saw, not from the root cause.
- Each level follows logically from the one before it: the "Because" of one
  entry is the subject of the next "Why".
- Stop when every why has an answer. Then reorganize the chain into 3 to 5 key
  levels.
- One or more levels must be actionable. "Human error" and "bad luck" are never
  an answer: ask why the system let the error through.
- The last level is the final root cause. It names something that can be changed:
  code, configuration, an alert, a test, a check in CI/CD, a process.
- Every "Because" rests on the accepted record or on a tool result of this run.
  A level you cannot support is a question to list in the postmortem's
  `open_questions`, not a level of the chain.
- When several hypotheses were accepted, the chain follows the primary root
  cause and may name the others as contributing factors.
