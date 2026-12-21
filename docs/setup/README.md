# Configure a project

Use this procedure after cloning the harness or when merging it into another repository. It implements the [approach contract](../../specs/development-approaches.md). Setup customizes instructions; it does not start product implementation, delegate work or deploy software.

## Compare the approaches

Both approaches use the same skill library, acceptance gates and maximum of three cycles per stage, including initial implementation. Choose based on how the work can be divided and the execution support available.

| Aspect | Agent Team | Single agent with multiple skills |
| --- | --- | --- |
| Working model | A coordinator assigns bounded tasks to workers with explicit roles and integrates their results. | One agent selects relevant skills and performs planning, implementation, self-review and verification sequentially. |
| Strengths | Separate worker contexts support focused assignments and review by another agent. Independent tasks can run in parallel when authorized. | Keeps decisions and implementation in one context, with no worker handoffs or integration between agents. |
| Trade-offs | Requires coordination, clear file ownership and review of the combined result. Incomplete handoffs or overlapping edits can cause rework. | Work proceeds sequentially, and the agent manages context across disciplines. Self-review is not independent review and may retain the same mistaken assumptions. |
| Time and token considerations | Parallel work can shorten elapsed time, but worker context, handoffs and integration add overhead. | Avoids worker-context and handoff overhead, but cannot parallelize work across agents; long tasks still need selective loading and checkpoints. |
| Execution requirements | Requires available, authorized delegation and a coordinator that owns the shared stage counter. | Requires one agent session; delegation is forbidden, including for review or model switching. |
| Suitable work | Work with separable scopes, clear interfaces or a need for review by a different agent. | Bounded features, tightly coupled changes or environments where delegation is unavailable. |
| Customization | Reuse the default roles and skills; adjust assignments and scoped project conventions. | Reuse the same skills; adjust project conventions and select only the procedures needed for the task. |
| Setup guide | [Configure an Agent Team](agent-team.md) | [Configure a single agent](single-agent.md) |

These are architectural trade-offs, not measured speed, token-cost or quality guarantees. Both approaches must provide evidence for required checks; neither replaces an independent human review required by the host project.

## Discover before customizing

1. Identify the target root. If the user wants to turn this clone into their project, adapt it in place. If they named an existing repository, merge there. If the target is ambiguous, ask before writing to either location.
2. Read target instructions, product specs, manifests, CI configuration and current task checkpoints. Record existing working changes. Preserve host policies and source-backed decisions. Do not infer a framework or cloud provider from a project name.
3. Select `agent-team` or `single-agent` from the user's request. Use the matching [team guide](agent-team.md) or [single-agent guide](single-agent.md). If no mode was requested, preserve legacy sequential-role operation; ask only when selecting a mode matters to setup.
4. Capture project facts in `docs/project-context.md` using the [context template](../../templates/project-context.md). Reference existing authoritative files instead of copying their contents. Ask only consequential unanswered questions; mark independent setup work ready separately.

## Reuse the defaults

Copy or merge these Markdown paths, retaining their relative layout: `AGENTS.md`, `RULES.md`, `agents/`, `skills/`, `docs/setup/`, `specs/workflow.md`, `specs/clarification-policy.md`, `specs/development-approaches.md`, `templates/` and `memory/README.md`. Preserve the target README and link it to this guide. Do not copy harness task records or lessons into a new project's history. Existing target history must remain intact.

For in-place adoption, preserve the harness's existing history as historical harness work; start a distinct project setup task and never treat harness checkpoints as product progress. Do not delete history to simulate an empty repository.

Create or resume `memory/tasks/setup-<project-id>.md`. Use a stable identifier. Merge the selected mode and context path into target `AGENTS.md` using an explicit entry such as `Development mode: single-agent` and `Project context: docs/project-context.md`. Keep mode in this single authoritative location; context links back to it. Do not rewrite every role or skill to repeat stack facts.

Create `docs/skill-matrix.md` from the [matrix template](../../templates/skill-matrix.md). Inventory every catalog skill, including capabilities needed later. Record applicability, local skill path, project-specific conventions, real commands/tools and missing prerequisites. A skill may be available while its runtime check is unavailable. Mark irrelevant capabilities with a reason; do not remove useful defaults merely because the first milestone does not use them.

Use the shipped team and skills first. Add a project-specific override only where a default does not fit; record its scope and source in project context. Resolve conflicts with governing instructions before dependent edits. External skills are optional additions and require the same coverage and dependency inspection.

The library lives in `skills/` as portable source. Follow [explicit loading](../../skills/README.md) when native discovery is unavailable. Do not promise automatic discovery, create machine-global installations or introduce symlinks as a setup prerequisite. If the user requests native installation, verify the client's supported location and preserve source-relative dependencies before configuring it.

## Verify and hand off

- Inspect merged instructions for one selected mode, valid local references, applicable skill coverage and policy conflicts. Check copied-file dependency closure, including skill references and templates.
- Verify commands against manifests or CI. Run safe local checks where tooling is present and the setup task calls for them. Report command availability separately from actual execution; never invent a passing result.
- Report configured files, unresolved decisions, missing tools/access and unverified behavior. A pending required check leaves the affected setup stage incomplete. Record the exact next action and remaining cycles.
- Give the next development prompt, naming the project spec and task ID. Setup completion is not product completion.

On repeated setup, read the existing record and context first, compare repository drift and apply only the needed changes. Keep prior decisions and source references, superseding them explicitly when changed. Preserve completed history and consumed cycle counts. Use the [validation scenarios](validation.md) when reviewing adoption changes.
