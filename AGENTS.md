# Codex project instructions

Read [the working rules](RULES.md) and [the delivery workflow](specs/workflow.md) before making changes. Start with the product specification for the requested behavior and the current task record, if one exists. Use [project memory](memory/README.md) to checkpoint or resume work.

## Select the approach

For a request to configure/customize this harness, start with [project setup](docs/setup/README.md). Route an Agent Team request to [team setup](docs/setup/agent-team.md) and a single-agent request to [single-agent setup](docs/setup/single-agent.md). Inspect the target before customizing; setup alone does not authorize product implementation or delegation.

Consuming projects record one `Development mode` entry here and link their project context. This unconfigured harness retains sequential-role behavior by default.

- `agent-team`: follow the team guide; delegate only when authorized and available.
- `single-agent`: perform all activities in one agent; never spawn workers.
- Unspecified: preserve existing sequential roles; do not assume a running team.

Select one or several procedures through the [skill catalog](skills/README.md). Load only relevant skills and context. Roles define responsibilities; skills do not override role scope or grant permission. Follow one shared maximum of three cycles per stage, including initial implementation.

## Role briefs

Load the brief for the role you need; single-agent work may consult relevant responsibilities without loading every brief.

| Role | Responsibility |
| --- | --- |
| [Coordinator](agents/coordinator.md) | Plan stages, sequence work and record checkpoints. |
| [Researcher](agents/researcher.md) | Investigate a focused question without changing repository state. |
| [General worker](agents/general-worker.md) | Carry out a small, isolated edit or check. |
| [Implementer](agents/implementer.md) | Implement a stage and repair assigned findings. |
| [Reviewer](agents/reviewer.md) | Review the diff against the contract and identify regressions. |
| [Tester](agents/tester.md) | Exercise acceptance criteria and report observed results. |
| [Design validator](agents/design-validator.md) | Compare an interface with the specified design reference. |
| [Validator](agents/validator.md) | Decide whether the evidence satisfies every required gate. |
| [Archivist](agents/archivist.md) | Preserve verified lessons for later tasks. |
