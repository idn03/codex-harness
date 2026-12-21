---
name: frontend
description: Implement browser UI components, client state and interactions in an existing frontend; use for rendering or interaction changes, not API-only work.
---

# Frontend

## Inputs

UI criteria/design, existing components, API contracts and host build/test commands. Read only the relevant project-context sections.

## Procedure

1. Find the closest component/state pattern and trace how data enters and leaves it. Reuse design tokens and established dependencies.
2. Implement changed states with semantic controls, predictable focus and explicit loading/error handling. Keep server authority and client presentation separate.
3. Handle stale requests, cleanup and responsive content where relevant. Avoid duplicating derived state or silently changing API contracts.
4. Run relevant component checks and inspect the changed flow in supported viewports when available. Report visual/runtime limitations rather than claiming browser verification from compilation.

## Deliverable and checks

A scoped UI change with observed interactions and regression evidence. Check changed success/error states, accessibility behavior and build/type compatibility as required.

## Composition and boundaries

Combine with ux-accessibility for design/interaction decisions, backend-api for contract changes and testing for acceptance coverage. Do not load unrelated infrastructure skills. Follow the [shared workflow](../../specs/workflow.md) and its stage budget; skills do not add permission, workers or retry cycles.
