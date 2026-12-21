---
name: backend-api
description: Implement server behavior and API contracts, including validation, authorization boundaries and failure responses; not for UI-only changes.
---

# Backend Api

## Inputs

Endpoint/service criteria, callers, schemas, authorization policy and host service commands. Read only the relevant project-context sections.

## Procedure

1. Trace request validation, identity, object access and persistence through the existing service layers.
2. Define or preserve input/output contracts, error semantics and compatibility. Resolve ambiguous side effects and authorization requirements before coding.
3. Implement bounded resource use and transactional behavior appropriate to the operation. Consider duplicate requests and retries for mutating endpoints.
4. Exercise permitted, rejected, invalid and dependency-failure paths through the supported service entry point. Check existing consumers when changing the contract.

## Deliverable and checks

A service change with contract and failure-path evidence. Validation includes object-level access behavior where applicable, not just a successful response.

## Composition and boundaries

Use database for schema/transaction changes, integrations for external calls and secure-implementation for changed security boundaries; testing covers observable results. Follow the [shared workflow](../../specs/workflow.md) and its stage budget; skills do not add permission, workers or retry cycles.
