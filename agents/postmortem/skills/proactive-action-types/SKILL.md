---
name: Proactive action types and fields
description: >-
  The nine types a postmortem's proposed action can have, what each field of an
  action holds, and the exact payload shapes of the two types that act on
  Autoheal's own alert handling. Use before drafting any proposed action.
---

# Proactive action types and fields

Each proactive action is a code-review-style comment for a downstream coding
agent or operator. It helps detect the failure faster or stops it from happening
again. It is never a step to restore service now: restarts, scaling, rollbacks
and other operational fixes are mitigations, and they stay on the hypothesis
record.

## Fields

- `title`: a short name for the action, for a list. At most ten words.
- `type`: one of the nine types below.
- `intent`: the ask, in at most three sentences. The "what to change", not the
  "how": under-specify rather than mis-specify. Operator voice for `autoheal_*`
  ("Suppress X for tenant=acme for 2h while ..."), coding-agent voice for
  `tenant_*` ("Propagate r.Context() through the checkout handler ...").
- `code_location`: a code path, package, or `service:package`. `tenant_*` only.
  `autoheal_*` uses `payload.matchers` or `payload.rule_id` as its locus.
- `code_repository`: the tenant repository the `code_location` lives in, as its
  full name (`org/repo`, not the folder name `github.com__org__repo@<agent>`).
  Read it from the repo under /workspace/git-repos/ you grounded against.
  `tenant_*` only.
- `payload`: machine-actionable structured data (matchers, ends_at,
  metric_type, ...). The source of truth for specifics.
- `citations`: the grounding list, each `{tool, cite, file?, line?, evidence_id?}`
  and re-resolvable later. `cite` is the query string or a short result snippet.
  `evidence_id` is copied verbatim from the `<evidence id="#ev-..."/>` tag that
  followed the tool result, when there was one.
- `benefit`: ONE declarative sentence: the operator-facing value of taking THIS
  action (what improves, what risk or noise goes away). Not a question, not a
  restatement of the intent, and not "because there is no X". The postmortem
  already explains the incident, so do not narrate the root cause again here.
- `root_cause`: only for code-fix and preventive actions that fix a concrete
  defect (for example `tenant_code_fix`): ONE declarative sentence naming the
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

`autoheal_*` act on Autoheal's own alert handling (the Alertmanager that Autoheal
runs for this project):

- `autoheal_suppress_alert`: a one-off silence (matchers + duration).
- `autoheal_tune_rule`: the alert response config: grouping, inhibit or mute.

`tenant_*` act on the tenant's own systems. Nothing executes them: they become
code review.

- `tenant_improve_log`: add or modify a log statement at a code locus.
- `tenant_improve_trace`: add or modify a tracing span at a code locus.
- `tenant_improve_metric`: add or modify a metric in the tenant's metric backend.
- `tenant_improve_alert`: add, modify or delete an alert in the alerts-as-code repo.
- `tenant_code_fix`: a code change that addresses the root cause.
- `tenant_improve_tests`: add or modify tests that would have caught the regression.
- `tenant_improve_ci_cd`: add or modify CI/CD checks that would have blocked it.

The tenant's observability stack is whatever its connected integrations imply,
plus what the project's skills say about it. Ground against whichever backend
the tenant actually runs.

## Payload shapes (`autoheal_*` only)

Write `payload` EXACTLY in these shapes. A matcher is
`{"name": str, "value": str, "isRegex": bool}`.

`autoheal_suppress_alert`:

```json
{"matchers": [<matcher>, ...], "duration_seconds": <int, 60..2592000>,
 "scope": "alert_group" | "fingerprint" | "label_set",
 "auto_expire_on_resolve": <bool>}
```

`autoheal_tune_rule`: set `tune_kind` to ONE of the three values below and
include ONLY the matching body object, with its required fields:

```json
{"tune_kind": "grouping_change",
 "grouping_change": {"group_by": [str, ...], "group_wait": "30s",
   "group_interval": "5m", "repeat_interval": "4h"}}

{"tune_kind": "route_mute_window",
 "route_mute_window": {"matchers": [<matcher>, ...],
   "mute_time_interval_name": str}}

{"tune_kind": "inhibit_rule_add",
 "inhibit_rule_add": {"source_matchers": [<matcher>, ...],
   "target_matchers": [<matcher>, ...], "equal": [str, ...], "label": str}}
```

Never invent a `tune_kind`, and never leave out the body of the kind you chose.

`tenant_*` actions carry `code_location` and `intent`, not an executable
payload. Any `payload` on them is advisory only (for example
`{"metric_type": "counter"}`).
