---
name: ux-accessibility
description: Design or validate user flows, interface states and accessibility when the task changes interaction or has a design reference; not for purely server-side edits.
---

# Ux Accessibility

## Inputs

User tasks, design reference, target viewports, accessibility requirements and current interface. Read only the relevant project-context sections.

## Procedure

1. Translate the user task into entry, success, empty, loading, error and recovery states that actually apply.
2. Check hierarchy and navigation against the reference. Specify keyboard order, focus restoration, labels and feedback for changed controls.
3. Use real content and relevant viewport sizes. Inspect contrast, overflow and assistive-technology semantics with available tools.
4. Record visual/interaction observations and gaps; distinguish static inspection from exercised keyboard or screen-reader behavior.

## Deliverable and checks

A flow/state specification or design-validation report with reference, viewport and observations. Missing design references or unavailable runtime checks remain explicit.

## Composition and boundaries

Use frontend to implement the interaction and testing for repeatable behavior checks. Design validation remains read-only when assigned that role. Follow the [shared workflow](../../specs/workflow.md) and its stage budget; skills do not add permission, workers or retry cycles.
