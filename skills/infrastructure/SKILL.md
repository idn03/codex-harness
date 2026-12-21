---
name: infrastructure
description: Configure runtime environments, containers or infrastructure as code when resources, isolation or environment topology change.
---

# Infrastructure

## Inputs

Target environment, existing IaC/container files, resource constraints, state and access policy. Read only the relevant project-context sections.

## Procedure

1. Inventory existing resources and ownership before proposing changes. Identify persistent state and resources that cannot be recreated without data loss.
2. Use host conventions for environments, least privilege, secret references and reproducible images. Keep application configuration distinct from secret values.
3. Inspect the proposed plan/diff for replacement, deletion and network exposure. Define state locking, recovery and drift handling appropriate to the tooling.
4. Run local validation and previews; apply only within explicit scope and authorization. Verify resulting health when execution is authorized and available.

## Deliverable and checks

An environment change with plan/preview evidence, state implications and operational checks. A clean plan is not evidence that resources were deployed.

## Composition and boundaries

Pair with ci-cd for automation and deployment for rollout. Stop dependent operations when target identity or persistent-state effects are unclear. Follow the [shared workflow](../../specs/workflow.md) and its stage budget; skills do not add permission, workers or retry cycles.
