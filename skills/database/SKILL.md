---
name: database
description: Design or change persistent schemas, queries and migrations when data shape or access changes; not for transient UI state.
---

# Database

## Inputs

Current schema, data volume/constraints, migration tooling, compatibility and recovery requirements. Read only the relevant project-context sections.

## Procedure

1. Inspect existing data assumptions, indexes and concurrent callers. Identify nullability, uniqueness, ownership and retention constraints.
2. Plan a compatible migration sequence for readers/writers, including backfill and validation. Avoid irreversible data transformations without an authorized recovery strategy.
3. Implement schema/query changes using host tools. Evaluate locks, transaction boundaries and query plans when relevant to expected volume.
4. Exercise forward migration and the supported rollback or forward-repair path on representative nonproduction data. Compare counts/invariants and query behavior.

## Deliverable and checks

A migration/query change with compatibility and recovery evidence. Missing representative data or untested rollback is reported explicitly.

## Composition and boundaries

Use backend-api for caller changes and performance for measured query bottlenecks. Production data mutations require their own authorization. Follow the [shared workflow](../../specs/workflow.md) and its stage budget; skills do not add permission, workers or retry cycles.
