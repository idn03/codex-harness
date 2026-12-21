# Agent Team setup and execution

> Configure and customize this harness to support the development of the [project name] software project using an Agent Team approach.

Follow the [common setup procedure](README.md), set `Development mode: agent-team` in target `AGENTS.md` and retain the default [role briefs](../../AGENTS.md). Setup configures a team; it does not launch it. Before execution, verify delegation is available and authorized by the user and governing runtime instructions. If unavailable, report the prerequisite and hold team execution. Do not silently label a single session as a team. A user may explicitly choose the single-agent mode instead.

## Default team

| Role | Activate when | Candidate skills from the catalog |
| --- | --- | --- |
| [Coordinator](../../agents/coordinator.md) | Planning, assignment, integration and recovery | requirements, planning, verification |
| [Implementer](../../agents/implementer.md) | A stage is ready to implement or repair | frontend, backend-api, database, integrations, or other relevant domain skills |
| [Reviewer](../../agents/reviewer.md) | A scoped revision is ready for read-only review | code-review; secure-implementation or ux-accessibility when relevant |
| [Tester](../../agents/tester.md) | Acceptance checks need execution or coverage | testing; relevant domain skills for failure cases |
| [Validator](../../agents/validator.md) | Final stage evidence is ready for a gate decision | verification |
| [Researcher](../../agents/researcher.md) | A focused unknown prevents a sound decision | debugging, architecture or requirements, constrained to read-only investigation |
| [General worker](../../agents/general-worker.md) | An isolated edit/check has clear scope | One relevant domain skill, or testing |
| [Design validator](../../agents/design-validator.md) | A stage has a specified design reference | ux-accessibility; frontend for interaction evidence |
| [Archivist](../../agents/archivist.md) | Verified lessons will help future work | documentation, constrained to project memory |

Use the [skill catalog](../../skills/README.md) to select procedures. The mappings are candidates, not mandatory bundles. Roles constrain skill actions: a reviewer using an implementation skill remains read-only. The usual path is coordinator → implementer → reviewer/tester → validator. Activate the other roles only when needed; nine roles do not require nine simultaneous workers. Specialize through shared project context before adding more roles.

## Handoff and integration

The coordinator sends each worker a bounded brief containing:

- Task record, stage ID, specification criteria and scoped readiness/decision sources.
- Current cycle (1–3), remaining cycles and assigned findings.
- Role, selected skills and only relevant project-context sections.
- Allowed paths, write/read-only scope, base revision and integration dependencies.
- Required checks, expected report fields and evidence pointers.
- Selected model/effort or documented fixed-session fallback.

Workers return changed paths/revision, criterion results, actual check results, open findings and blockers. They do not update the shared task record or launch extra workers unless explicitly assigned and authorized. The coordinator serializes task-record writes and accepts evidence only for the integrated revision.

Parallel assignments require independent scopes or read-only work. Assign one writer per shared file. Do dependent changes in order; use separate worktrees only when host tooling and branch policy support them. If overlap or drift appears, stop conflicting writes, inspect the combined state, resolve within the current stage and refresh affected evidence. After integration, review cross-component behavior as well as individual patches.

## Bounded repair loop

The [shared workflow](../../specs/workflow.md) owns one counter per stage. The coordinator records cycle 1 before initial implementation. One cycle covers implementation/assigned repairs, review, required tests and validation. Several role calls within that cycle share its budget.

1. If every required gate passes, write completion and move to the next eligible stage.
2. If validation finds repairable failures, record findings and evidence. If fewer than three cycles have been consumed, assign the next cycle with the narrowed repair scope.
3. Re-review repairs and rerun affected checks; unchanged valid evidence can be reused. Never reuse stale results for modified inputs.
4. If cycle 3 fails, record recovery and stop. List unresolved criteria, causes, evidence, consumed cycles and the exact decision or prerequisite needed. An explicit human decision is required before further repair.
5. Stop earlier for an unavailable prerequisite that another repair cannot resolve. Missing checks do not pass.

A worker change, model change, new skill, resumed session or nested subtask does not reset or multiply the counter. Do not rename the same failed work into another stage to evade the limit. Resume from the task record, compare drift and retain consumed history. Single-agent mode follows this same budget.

After setup, a development request can name the product spec and authorize delegation explicitly:

> Implement specs/<feature>.md using the configured Agent Team. Use authorized subagents where the runtime supports them, follow the shared three-cycle stage limit, and record evidence in memory/tasks/<feature>.md.
