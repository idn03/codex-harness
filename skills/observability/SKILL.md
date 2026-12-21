---
name: observability
description: Add or use logs, metrics, traces and operational response procedures when service health or incident recovery is in scope.
---

# Observability

## Inputs

User-impact indicators, runtime topology, existing telemetry, incident or SLO requirements. Read only the relevant project-context sections.

## Procedure

1. Connect user-visible symptoms to a small set of health signals. Define ownership and actionable alert thresholds without unbounded metric labels.
2. Instrument relevant boundaries with correlation and useful error context while excluding secrets and unnecessary personal data.
3. For incidents, establish impact and authorized stabilization actions first; preserve evidence and investigate the cause after containment.
4. Exercise alerts/runbooks and verify recovery against user-facing signals. Capture follow-up actions and distinguish observed recovery from a plausible explanation.

## Deliverable and checks

Actionable telemetry/runbook changes or an incident record with timeline, evidence and follow-up ownership. Untested alerts and unverified recovery remain explicit.

## Composition and boundaries

Use debugging for cause investigation, deployment for release recovery and documentation for maintained runbooks. Live operational mutations require scoped authority. Follow the [shared workflow](../../specs/workflow.md) and its stage budget; skills do not add permission, workers or retry cycles.
