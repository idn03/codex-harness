# Single-agent setup and execution

> Configure and customize this harness to support the development of the [project name] software project using a single-agent approach with multiple skills covering the complete software development lifecycle, from frontend to DevOps.

Follow [common setup](README.md) and set `Development mode: single-agent` in target `AGENTS.md`. Reuse the complete default [skill library](../../skills/README.md). Record capability applicability and actual tools in the project matrix; specialize only relevant differences in project context.

One agent performs planning, implementation, self-review, testing and validation sequentially. Do not spawn, delegate to or request review from another agent, including through a selected skill. Role briefs may clarify responsibilities when useful; they are not nine mandatory context loads. The agent owns the task record and shared stage counter.

For each stage:

1. Read the specification, checkpoint and relevant context. Establish scoped readiness under the clarification policy.
2. Map criteria to the smallest sufficient skill set using the catalog. Record skills, purposes and dependencies; load only those bodies and required references. Multiple skills can be selected together, with dependent actions executed in order.
3. Implement within assigned paths, using the documented host commands and conventions. Stop dependent work for missing prerequisites or consequential unknowns.
4. Inspect the resulting diff as self-review, run the required checks and validate evidence for the final revision. Never describe self-review as independent review.
5. Follow the [shared workflow](../../specs/workflow.md): initial implementation is cycle 1; failures may lead to cycles 2 and 3. After the third failed cycle, or an external blocker earlier, write recovery and stop. Switching skills or resuming a session does not reset the counter.

Where a host policy requires independent human review, prepare the reviewable result and report that external gate pending. Do not simulate independence or spawn an agent to bypass the selected mode.

After setup, use a product-development request such as:

> Implement specs/<feature>.md using the configured single-agent approach. Select the necessary skills, follow the shared three-cycle stage limit, and record evidence in memory/tasks/<feature>.md.
