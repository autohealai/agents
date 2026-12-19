# Postmortem

Writes the postmortem of an incident whose root cause was accepted: a 5 Whys analysis, the impact and timeline, and grounded, self-validated actions that would detect the failure faster or prevent it, saved as one `postmortem` artifact.

It follows [`incident-response`](../incident-response/). That agent returns `hypothesis_artifact_id`, the record of the root cause it verified. Once a person accepts that root cause, give the id to this agent. It reads the record, builds a 5 Whys chain from the symptom down to causes someone can act on, and drafts candidate actions from the chain. Each candidate is grounded in your code, metrics and alerts, then passes a validation gate: what the agent cannot defend is dropped and listed with the reason. It returns `postmortem_artifact_id`, `title`, `root_cause` and `action_count`.

An action has one of nine types. Seven are changes to your own systems, written as code review for a person or a coding agent: a code fix, a log, a trace, a metric, an alert, a test or a CI/CD check. Two are changes to how Autoheal handles your alerts: a bounded silence, or a grouping, inhibit or mute rule. The agent proposes them; it applies none.

## Files

```
agents/postmortem/
  agent.yaml
  artifact-templates/postmortem/TEMPLATE.md
  artifact-templates/postmortem/renderer.liquid
  artifact-templates/postmortem/schema.json
  catalog.yaml
  evals/action-discipline.yaml
  evals/action-grounding.yaml
  evals/five-whys-quality.yaml
  evals/postmortem-completeness.yaml
  instructions.md
  skills/action-validation/SKILL.md
  skills/five-whys/SKILL.md
  skills/proactive-action-types/SKILL.md
```

The agent lists no `skills`, so it gets the three skills in its own `skills/` folder and every skill in your project: your team's notes on its observability stack and alerts-as-code reach it too. The `postmortem` artifact template is named as `postmortem`, the project's template.

## Use it

1. In Autoheal, create an agent named `postmortem` and paste [`agent.yaml`](agent.yaml) into its editor.
2. In the agent's file tree, create `instructions.md` and paste [`instructions.md`](instructions.md) into it.
3. Copy the `skills/` and `evals/` folders into the agent's file tree at the same paths.
4. Put the `postmortem` template at the project's `artifact-templates/postmortem/`, at the top of the project rather than inside the agent's folder, and paste the three files from [`artifact-templates/postmortem/`](artifact-templates/postmortem/) into it.
5. Connect the integrations it reads from: your code host, metrics, logs and alerting. It uses whatever is connected.
6. Run it once by hand on an incident `incident-response` already investigated, and read the postmortem before you start it automatically:

   ```
   autoheal run postmortem "Write the postmortem for inc-4474" --arg hypothesis_artifact_id=<id>
   ```

To run it after a person approves the root cause, make the incident a work type: an automation runs `agents:incident-response`, an action a person takes approves the root cause, and a second automation runs `agents:postmortem` with `hypothesis_artifact_id`.

## Safety

It only reads your systems. The one thing it writes is its own `postmortem` artifact in Autoheal. It never changes a live resource, pushes a commit, opens a pull request, creates a silence or changes an alert rule, and it never edits the hypothesis record.
