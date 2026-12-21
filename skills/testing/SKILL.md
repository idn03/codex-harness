---
name: testing
description: Design and run checks for acceptance criteria or regression risks across software layers; avoid adding tests that merely mirror implementation.
---

# Testing

## Inputs

Criteria, changed paths, current test tools, supported entry points and failure evidence. Read only the relevant project-context sections.

## Procedure

1. Map observable behaviors and relevant failures to existing coverage. Choose the lowest layer that proves the behavior; use integration checks for real boundaries.
2. Add focused cases only for meaningful gaps. Use deterministic data and isolate side effects; ensure a regression check detects the original defect when feasible.
3. Run targeted checks and required broader suites on the actual revision. Record command, working directory, exit status and concise assertion/output.
4. Investigate unexplained failures rather than masking them with retries. Separate unavailable environment, flaky observation and product defect; return findings within the current cycle.

## Deliverable and checks

Acceptance coverage and actual results, with missing environments and untested behavior named. A green mock-only suite does not prove a live dependency works.

## Composition and boundaries

Combine with the changed domain skills; debugging handles unknown causes and verification consumes evidence. Test execution alone does not grant release permission. Follow the [shared workflow](../../specs/workflow.md) and its stage budget; skills do not add permission, workers or retry cycles.
