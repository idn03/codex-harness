# Spec-driven delivery

## Specification

A behavior change begins with a human-owned specification under `specs/`. Identify its owner or authorizing request, scope, observable behavior, invariants and acceptance criteria. Give criteria stable identifiers so a check or finding can refer to one requirement. Keep code, pseudocode and examples outside specifications.

Codex may draft revisions within the user's request. A draft that changes a product decision beyond that request needs the owner's decision before implementation. Record amendments and their affected criteria in the task record. A fix that restores specified behavior uses the existing criteria.

Before any code edit, apply the [requirement clarification policy](clarification-policy.md) and record its basis in the [task record](../memory/README.md). At least 95% understanding requires supported outcome, scope, constraints, acceptance criteria and assumptions, with no open consequential decision affecting the code to be changed. A self-reported confidence score alone is insufficient. Ask a targeted question and wait for the human's answer before dependent edits. Reuse existing answers with their sources. Clear requests proceed without blanket reconfirmation; independent work may continue with its own supported scope.

## Planning and execution

Before editing the implementation, record an ordered plan with stable stage IDs, dependencies, allowed paths, criteria and required checks for each stage. Use the smallest plan that covers the request. Select checks from the host project's tooling or define a reproducible inspection for a documentation-only criterion.

Choose the first unfinished stage in plan order whose dependencies have completion checkpoints. Implement, review the affected behavior, run the required tests and validate the final revision against each criterion. Include design review when the contract requires design evidence. If a fix or new test changes the reviewed revision, review the affected changes and refresh affected checks before completion.

## Development mode and skills

Use the selected approach in `AGENTS.md` under the [approach contract](development-approaches.md). An unconfigured repository keeps sequential-role behavior. Team work follows the [team guide](../docs/setup/agent-team.md) with authorized delegation; [single-agent work](../docs/setup/single-agent.md) forbids delegation. Select relevant procedures from the [skill catalog](../skills/README.md) and record purposes and dependencies. Multiple skills share the stage's acceptance criteria and budget.

## Model selection

The coordinator selects a model and reasoning effort before each activity. Honor explicit user selections and workspace restrictions first. Apply the first matching row below. Use the project's preferred available model for each row, or the listed default when supported.

| Activity | Default selection |
| --- | --- |
| Requirements analysis, planning, task assignment, research, or diagnosis with an unknown cause | Astra with high reasoning |
| Work in any role involving conflicting evidence, a consequential design decision, or unclear effects across component boundaries | Astra with high reasoning |
| Bounded implementation, known-cause fixes, routine logic review, test execution, evidence checks, or checkpoint summaries with explicit criteria | Sol with low reasoning |
| Work whose scope or verification method is still unclear | Astra with high reasoning to resolve the uncertainty |

Reclassify when evidence changes. A failed check with a known local fix can stay on Sol. An unexplained failure or a recurrence after repair calls for Astra to diagnose it. Once the cause, fix scope and verification method are clear, return bounded work to Sol. Model changes preserve the stage order, consumed cycles and required gates.

In team mode, apply the selection through an authorized model-selectable worker when available. In single-agent mode, never spawn a worker to change models; use the current session or a supported in-session switch. Reuse a matching session for related work. If a preferred model is unavailable, use a supported equivalent for the activity. If switching is unavailable, record the active session as the fallback and proceed where its work can be verified. Use the recovery procedure when a required decision or check remains unresolved.

## Gates and recovery

For every required check, record the criterion, affected files or revision, command or inspection method, actual result and concise evidence. Use the [check template](../templates/check.md) or equivalent fields in the task record. Use the host project's existing tools; the harness adds no executable tooling. A command gate requires its actual exit status. A manual gate requires an observation someone else can reproduce. Expected behavior is not passing evidence. A missing, skipped or unavailable required check leaves the stage incomplete.

Allow at most three cycles per stage, counting the initial implementation. The coordinator (or the sole agent) records the current cycle before work and owns the single shared counter. A cycle covers implementation or assigned repairs, review, required checks and validation. Passing all gates ends the stage early. A repairable failed cycle may advance to the next cycle only while budget remains; record its findings, cause, evidence and assigned repair.

All worker calls and selected skills share this counter. No nested retry budget, worker/model change, skill switch, session resume or relabeling of failed work can reset or multiply it. After cycle 3 fails, write recovery and halt. Stop earlier for a missing prerequisite that another attempt cannot resolve. Recovery names unresolved criteria, consumed cycles, evidence and the exact prerequisite or human decision needed. A missing or skipped required check is not a pass.

Only a completion checkpoint satisfies a dependency. On resume, read the original plan and latest checkpoint, compare the recorded state with the working tree, and refresh evidence affected by drift. Preserve stage order, completed history and consumed cycles. An exhausted stage needs an explicit human decision on revised scope, prerequisites or a new repair budget before further repair. Record that decision before continuing.

## Default Markdown policy acceptance

- **MD-1:** The harness consists of Markdown instructions, role briefs and optional record templates. Adoption requires copying and merging these files, without harness scripts, packages or a distribution manifest.
- **MD-2:** Before dependent code edits, Codex records its understanding and asks about unresolved consequential requirements. Clear requests need no blanket confirmation.
- **MD-3:** Human decisions retain their source and are reused while applicable. Silence cannot resolve an open consequential choice.
- **MD-4:** Checks use the host project's tooling or reproducible inspection. Records identify the affected files or revision, actual observations and unverified behavior.
