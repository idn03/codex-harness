---
name: debugging
description: Investigate a reproducible failure or unexplained regression to establish its cause before repair; skip diagnosis already supported by current evidence.
---

# Debugging

## Inputs

Failure report, expected behavior, affected revision, logs and reproducible environment. Read only the relevant project-context sections.

## Procedure

1. Reproduce the smallest failing path and capture expected versus observed behavior. If reproduction is unavailable, record the limitation rather than guessing a cause.
2. Trace inputs across boundaries until the first divergence. Form a falsifiable hypothesis and run a focused observation or experiment.
3. Separate root cause from downstream symptoms. Check whether the same cause affects adjacent callers or supported configurations.
4. Describe the smallest repair and a regression check; hand off evidence within the current stage budget. Do not change several unrelated factors to make a failure disappear.

## Deliverable and checks

A supported cause, affected scope and regression method, or a precise unresolved question. Verification distinguishes an observed cause from a plausible hypothesis.

## Composition and boundaries

Combine with the affected domain skill for repair and testing for regression. Escalate an unavailable prerequisite or exhausted cycle instead of continuing experiments indefinitely. Follow the [shared workflow](../../specs/workflow.md) and its stage budget; skills do not add permission, workers or retry cycles.
