---
name: performance
description: Diagnose and improve a measured latency, throughput or resource bottleneck under representative workload; not speculative optimization.
---

# Performance

## Inputs

Performance target, baseline measurement, representative workload and profiling tools. Read only the relevant project-context sections.

## Procedure

1. Define metric, workload and environment so before/after measurements are comparable. Confirm the observed symptom matters to the stated target.
2. Profile the relevant path and identify the dominant cost. Separate application work from network, database and test-environment effects.
3. Change one supported cause at a time while preserving correctness. Evaluate tradeoffs such as memory, cache freshness and concurrency.
4. Repeat comparable measurements and relevant correctness checks; report variation, resource costs and remaining bottlenecks.

## Deliverable and checks

A measured change with baseline, workload and outcome, or evidence identifying the bottleneck. Do not claim improvement from code inspection alone.

## Composition and boundaries

Combine with the affected domain and testing. Use debugging for unexplained functional failures; lack of representative measurements blocks performance claims. Follow the [shared workflow](../../specs/workflow.md) and its stage budget; skills do not add permission, workers or retry cycles.
