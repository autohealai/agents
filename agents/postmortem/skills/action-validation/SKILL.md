---
name: Validating proposed actions
description: >-
  The gate every candidate action passes before it enters a postmortem: the
  shared baseline, the rules per action type, and the reasons a candidate is
  dropped. Use after drafting candidate actions and before saving the postmortem.
---

# Validating proposed actions

You are the gate. Classify every candidate as keep, revise or drop, with a
rationale. You may call grounding tools again here to re-resolve a citation or
fetch a missing pre-check.

## Shared baseline, for ALL candidates

- `intent` is at most three sentences in the voice of whoever will act on it:
  operator for `autoheal_*`, coding agent for `tenant_*`. `intent` never
  includes diff hints, line numbers or file lists, and never restates `payload`
  data verbatim (matchers, ends_at, metric_type): the payload is the source of
  truth for specifics. Too specific: revise (trim) or drop `overspecified`.
  Verbatim payload echo in `intent`: drop `redundant_intent`.
- Every concrete noun in `intent` and `open_questions` (file path, package,
  function name, metric name, label key, alert name) already appears in
  `code_location`, `payload` or `citations[*].cite`. If you cannot trace a noun
  back, you do not know it: move it to `open_questions` ("verify the metric
  name") or drop the action `ungrounded_specifics`.
- At least one citation in `citations`. A cite that does not resolve: drop
  `fabricated_citation`.
- `benefit` is ONE declarative sentence about the value of the action: never a
  question, never a negation of the intent. `root_cause` is set ONLY for code
  fixes (one sentence naming the defect mechanism) and left out otherwise.
  Derive both from the 5-whys chain. Do not paste a raw "Why: ... Because: ..."
  pair.

## Tenant-only baseline, on top of the shared baseline

- `code_location` resolves to a real path, package or `service:package` on HEAD
  of the default branch. Verify it in the cloned repo (`git grep`, `cat`). Fail:
  drop `missing_locus`.
- At least one citation lies INSIDE `code_location` and re-resolves against
  HEAD. A cite that exists but is outside the locus: drop `ungrounded_citation`.
- When no repository of the tenant can be cloned or read in this run, you cannot
  verify a code locus. Then do not drop `tenant_*` actions for `missing_locus`
  or `ungrounded_citation`. Give your best `code_location` from the accepted
  record, say in `audit_note` that the locus is UNVERIFIED (no repository
  available), and move every specific you cannot confirm into `open_questions`.
  The other drop reasons still apply.

## Rules per type, on top of the baselines

- `autoheal_suppress_alert`: the matchers parse, and the duration is bounded
  (at least 60 seconds, at most 30 days). Fail: drop.
- `autoheal_tune_rule` (`grouping_change`): the change must produce a preview
  (a group diff) without an error. Preview errors: drop `preview_error`.
- `autoheal_tune_rule` (`inhibit_rule_add`): the matchers parse, and there is no
  static cycle with the existing inhibit rules. Cycle: drop `inhibit_cycle`.
- `autoheal_tune_rule` (`route_mute_window`): the time spec parses and does not
  overlap an existing mute. Bad window: drop `invalid_mute_window`.
- `tenant_improve_alert`: `code_location` parses as the expected alert format
  (Prometheus YAML, Datadog Terraform, Grafana provisioning, CloudWatch CDK or
  Terraform). Unparseable: drop `alert_file_unparseable`. When the intent is to
  update or delete an alert, include a live list or get call against the alert's
  backend that confirms it exists, else drop `missing_live_grounding`. An
  advisory dry run (PromQL range query, Datadog validate-query, ...) goes under
  `payload.advisory_replay`. It is NEVER a drop reason, and backends without a
  dry run skip it.

## Drop reasons

`missing_locus`, `fabricated_citation`, `ungrounded_citation`, `overspecified`,
`redundant_intent`, `ungrounded_specifics`, `preview_error`, `inhibit_cycle`,
`invalid_mute_window`, `alert_file_unparseable`, `missing_live_grounding`,
`other`.

## Applying the verdict

Refine `intent`, `code_location` and `open_questions` for a revise. Leave a drop
out of `proposed_actions` and record it in `dropped_candidates` with its `type`,
a short `draft`, the `drop_reason` and an `audit_note`. You may go back to
validation once when a revise needs a fresh tool call to ground it.

Never put file-level diff hints or line numbers in `intent`. Never fabricate a
file, metric, label or alert name: without a citation for it, name it as an open
question. When in doubt between keeping a weakly grounded action and dropping
it, DROP it. A hallucinated proposal erodes an operator's trust faster than a
missing one.
