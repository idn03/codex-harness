---
name: architecture
description: Design or evaluate component boundaries and consequential technical choices when a change crosses systems or introduces a new subsystem.
---

# Architecture

## Inputs

Product criteria, existing architecture, scale/reliability constraints and known decisions. Read only the relevant project-context sections.

## Procedure

1. Map data flow, trust boundaries, ownership and existing interfaces. Identify constraints that actually distinguish alternatives.
2. Compare a small set of viable options on compatibility, operating cost, failure recovery and migration effort. Prefer existing patterns when they satisfy the contract.
3. Record interface responsibilities and failure behavior. Obtain sourced decisions for consequential unresolved tradeoffs before dependent implementation.
4. Define migration/integration order and checks that would falsify the chosen design. Keep speculative future capabilities outside scope.

## Deliverable and checks

A bounded design decision with interfaces, tradeoffs and validation plan. Verify every cross-component requirement has an owner and observable integration check.

## Composition and boundaries

Combine with backend-api, database or infrastructure as needed. Do not trigger for a local edit with established boundaries. Follow the [shared workflow](../../specs/workflow.md) and its stage budget; skills do not add permission, workers or retry cycles.
