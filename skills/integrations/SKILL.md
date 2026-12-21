---
name: integrations
description: Connect external APIs, webhooks or asynchronous services when contracts, retries and failure isolation matter; not for purely internal function calls.
---

# Integrations

## Inputs

Provider contract/version, sandbox access, event/request schemas and business side-effect rules. Read only the relevant project-context sections.

## Procedure

1. Identify ownership of authentication, timeouts, rate limits and data mapping. Use established client libraries where appropriate.
2. Define failure handling, retry limits and idempotency for mutating operations. Validate webhook origin through established mechanisms and handle duplicate or out-of-order events.
3. Keep provider details behind the existing boundary and protect credentials from logs. Distinguish temporary failure from permanent rejection.
4. Exercise success, timeout, malformed payload and duplicate-delivery paths using supported sandbox or contract fixtures. Report which provider behavior was actually observed.

## Deliverable and checks

An integration with documented contract and bounded failure behavior. Fixture-only success is not proof of live interoperability.

## Composition and boundaries

Use backend-api for local endpoints, secure-implementation for trust changes and testing for contract checks. Missing external access blocks live verification, not independent local work. Follow the [shared workflow](../../specs/workflow.md) and its stage budget; skills do not add permission, workers or retry cycles.
