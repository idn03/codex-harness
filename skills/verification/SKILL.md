---
name: verification
description: Validate whether current evidence satisfies every stage criterion before claiming completion; use after implementation and required checks.
---

# Verification

## Inputs

Specification criteria, final revision/files, review findings and actual check output. Read only the relevant project-context sections.

## Procedure

1. Map every criterion to evidence for the current inputs. Distinguish command results, manual observations and expectations.
2. Check exit statuses, required environments and unresolved findings. Refresh evidence invalidated by a repair or integration change.
3. Return PASS only when all required gates are satisfied; otherwise identify FAIL or UNAVAILABLE and the exact next check or repair.
4. Check the shared stage counter. Return third-cycle failure for recovery; missing evidence cannot be deferred into a completion claim.

## Deliverable and checks

A criterion-by-criterion gate decision identifying source revision and unverified behavior. Completion requires actual evidence, not the presence of a test or skill file.

## Composition and boundaries

Use testing to obtain missing runnable evidence, code-review for implementation concerns. Validation is read-only; the task owner records the checkpoint. Follow the [shared workflow](../../specs/workflow.md) and its stage budget; skills do not add permission, workers or retry cycles.
