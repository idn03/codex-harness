---
name: project-scaffolding
description: Initialize a new software project or missing application foundation after stack decisions are settled; not for configuring the harness or adding a feature to an established application.
---

# Project scaffolding

## Inputs

Agreed product scope, stack decisions, target directory and project context. Verify the target and existing contents before generating anything.

## Procedure

1. Confirm application initialization is authorized separately from harness setup. Resolve consequential stack choices through requirements or architecture; do not pick a framework from the project name.
2. Inspect host conventions and choose the smallest supported starter that fits the agreed stack. Check generator instructions and versions before use; preserve existing files and history.
3. Create only the needed application structure and configuration. Keep secrets in supported external configuration, document local prerequisites and use the project's dependency management conventions.
4. Establish a runnable entry point and real build/test commands. Run a minimal smoke check and record unavailable dependencies; avoid generating unused services or empty architecture layers.

## Deliverable and checks

A working application foundation with a verified entry point, commands and dependency versions. Confirm existing harness instructions still resolve and no generated file erased host policy. A generated directory alone is not evidence the application runs.

## Composition and boundaries

Use frontend or backend-api for the first feature, ci-cd for an explicitly requested pipeline and infrastructure for required runtime resources. A configured harness does not imply permission to generate the product. Follow the [shared workflow](../../specs/workflow.md); initialization uses the current stage budget and never resets it.
