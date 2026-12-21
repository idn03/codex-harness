---
name: code-review
description: Review a scoped implementation diff for specification compliance, regressions and maintainability; findings only, without editing the reviewed code.
---

# Code Review

## Inputs

Stage criteria, exact diff/revision, callers, tests and evidence. Read only the relevant project-context sections.

## Procedure

1. Compare each changed behavior with the specification, including compatibility and failure paths. Read relevant callers instead of relying on the author summary.
2. Inspect boundary validation, state transitions and dependency effects proportional to the change. Distinguish demonstrated issues from preferences.
3. Attach each actionable finding to a path, criterion, severity and concrete failing condition. Identify missing or stale evidence separately.
4. Review repaired areas and affected callers again. State coverage and remaining limitations; label self-review when reviewing your own changes.

## Deliverable and checks

A scoped review report with actionable findings or explicit coverage supporting no findings. An empty report without inspected scope is not a passing review.

## Composition and boundaries

Add domain guidance only for relevant risks. Testing supplies observations; verification decides all-gates completion. Remain read-only even when a companion skill describes edits. Follow the [shared workflow](../../specs/workflow.md) and its stage budget; skills do not add permission, workers or retry cycles.
