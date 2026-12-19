---
id: postmortem
name: Postmortem
description: "The postmortem of one incident: the accepted root cause, a 5 Whys chain, the impact, a timeline, and the grounded actions that would detect the failure faster or prevent it."
format: application/json
---

One postmortem per incident. It covers ALL accepted hypotheses of that incident, not one each.

- `title`: clear and specific, named after the main root cause ("Database Connection Pool Exhaustion Due to Query Leak"), not after the symptom.
- `incident`: the incident's name or key, when the request gave one. Leave it out otherwise.
- `hypothesis_artifact_ids`: the id of every accepted hypothesis record this postmortem was written from.
- `root_cause`: the final actionable root cause, in one or two sentences. Never "human error" or "bad luck".
- `five_whys`: 3 to 5 entries, each "Why: [question]? Because: [answer]", from the symptom down to the root cause. Each level follows from the one before it.
- `impact_summary`: duration, affected users and services, business impact. State only what the record or a tool result shows; say what is unknown.
- `timeline`: at most 5 key events, each starting with its timestamp ("14:30 UTC - First 500 errors detected").
- `proposed_actions`: the actions that survived validation. They detect the failure faster or prevent it; a step that restores service now (restart, scale, rollback) is a mitigation and does not belong here. Every action carries at least one citation. An empty list is a valid answer when no candidate could be defended.
- `dropped_candidates`: every candidate that validation dropped, with its reason. Leave it out when nothing was dropped.
- `open_questions`: what the postmortem could not settle and a person should answer.

Never write a file, metric, label or alert name you did not read in a tool result of your own run. An `evidence_id` is copied verbatim from an `<evidence id="#ev-..."/>` tag that followed a tool result; an id you did not see is not evidence.
