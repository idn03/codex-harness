---
name: planning
description: Turn agreed requirements into ordered, bounded delivery stages with dependencies and checks; use after requirements are sufficiently clear.
---

# Planning

## Inputs

Current specification, working-tree state, host commands and task history. Read only the relevant project-context sections.

## Procedure

1. Map criteria to the smallest stages that can be reviewed and verified independently. Identify shared files and integration dependencies.
2. Assign stable stage IDs, allowed paths, required checks and completion dependencies. Choose reproducible inspection for documentation-only behavior.
3. Record current cycle and budget before work. Plan repair/verification inside the same stage instead of introducing separate retry budgets.
4. Select mode-compatible roles and skills; pass only relevant context. On resume, compare the recorded state with actual changes before continuing.

## Deliverable and checks

An ordered task plan with criteria, ownership and verification. Check that no stage depends on an incomplete prerequisite and no required check lacks an execution method.

## Composition and boundaries

Use requirements only for unresolved product behavior; verification for stage completion. Planning itself does not authorize delegation or release. Follow the [shared workflow](../../specs/workflow.md) and its stage budget; skills do not add permission, workers or retry cycles.
