---
name: deployment
description: Plan or execute an authorized release with health gates and rollback or forward recovery; not for general CI authoring.
---

# Deployment

## Inputs

Tested artifact/revision, target identity, release authority, migration and rollback constraints. Read only the relevant project-context sections.

## Procedure

1. Confirm the exact artifact, environment and applicable approval. Check readiness of dependencies and required migrations before rollout.
2. Define staged exposure, success metrics, observation window and stop/rollback thresholds from the project requirements.
3. Prepare the recovery procedure and ensure artifact/config compatibility. Rehearse on nonproduction systems where required by the stage.
4. Execute only authorized actions, observe health and record the deployed identity. If gates fail, follow the authorized recovery path; do not expand blast radius to troubleshoot.

## Deliverable and checks

A release plan or observed release report with artifact, target, gates and recovery status. Distinguish prepared, deployed and verified states.

## Composition and boundaries

Use ci-cd for artifact production, database for migrations and observability for health evidence. Missing access or approval blocks deployment without blocking preparation. Follow the [shared workflow](../../specs/workflow.md) and its stage budget; skills do not add permission, workers or retry cycles.
