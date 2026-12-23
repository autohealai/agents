---
name: Proactive action types and fields
description: >-
  The seven types a postmortem's proposed action can have and what each field
  of an action holds. Use before drafting any proposed action.
---

# Proactive action types and fields

Each proactive action is a code-review-style comment for a downstream coding
agent or operator. It helps detect the failure faster or stops it from happening
again. It is never a step to restore service now: restarts, scaling, rollbacks
and other operational fixes are mitigations, and they stay on the hypothesis
record.

## Fields

- `title`: a short name for the action, for a list. At most ten words.
- `type`: one of the seven types below.
- `intent`: the ask, in at most three sentences. The "what to change", not the
  "how": under-specify rather than mis-specify. Write it in the voice of a
  coding agent's task ("Propagate r.Context() through the checkout handler ...").
- `code_location`: a code path, package, or `service:package`. Required.
- `code_repository`: the tenant repository the `code_location` lives in, as its
  full name (`org/repo`, not the folder name `github.com__org__repo@<agent>`).
  Read it from the repo under /workspace/git-repos/ you grounded against.
- `payload`: optional, advisory structured data (`{"metric_type": "counter"}`,
  an alert's `advisory_replay`). When present it is the source of truth for
  those specifics, and `intent` does not repeat them.
- `citations`: the grounding list, each `{tool, cite, file?, line?, evidence_id?}`
  and re-resolvable later. `cite` is the query string or a short result snippet.
  `evidence_id` is copied verbatim from the `<evidence id="#ev-..."/>` tag that
  followed the tool result, when there was one.
- `benefit`: ONE declarative sentence: the operator-facing value of taking THIS
  action (what improves, what risk or noise goes away). Not a question, not a
  restatement of the intent, and not "because there is no X". The postmortem
  already explains the incident, so do not narrate the root cause again here.
- `root_cause`: only for code-fix and preventive actions that fix a concrete
  defect (type `code`): ONE declarative sentence naming the
  specific mechanism at the locus (what the bug actually is), such as
  "CreateWebhookEvent runs before the integration is resolved, so it writes a
  nil FK". Leave it out for observability and alert actions: there the benefit
  says everything, and a root cause would only negate the intent ("there is no
  metric/log/alert").
- `risk_level`: `low`, `medium` or `high`: the risk of making the change.
- `reversible`: whether the change can be undone without data loss.
- `open_questions`: decisions you deliberately leave to the downstream agent or
  operator ("choose the metric name", "verify the label key is unused"). The
  honesty slot: when in doubt, write an open question, do not fabricate a
  specific. Each entry names one concrete undetermined decision, never general
  advice.
- `audit_note`: why the action survived validation (keep, or revise and what
  changed). For the reviewer of the postmortem, not for whoever acts on it.

## Types

Every action changes the tenant's own systems. Nothing executes it: it becomes
code review for a person or a coding agent.

- `code`: a code change that addresses the root cause.
- `log`: add or modify a log statement at a code locus.
- `trace`: add or modify a tracing span at a code locus.
- `metric`: add or modify a metric in the tenant's metric backend.
- `alert`: add, modify or delete an alert in the alerts-as-code repo.
- `tests`: add or modify tests that would have caught the regression.
- `ci_cd`: add or modify CI/CD checks that would have blocked it.

Never propose a change to Autoheal's own alert handling (a silence, or a
grouping, inhibit or mute rule): those are not postmortem actions.

The tenant's observability stack is whatever its connected integrations imply,
plus what the project's skills say about it. Ground against whichever backend
the tenant actually runs.
