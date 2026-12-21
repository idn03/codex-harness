---
name: ci-cd
description: Create or change build, test and artifact pipelines with reproducible gates; use for CI configuration, not for executing a production release alone.
---

# Ci Cd

## Inputs

Existing CI files, manifest commands, supported runtimes, artifact and branch policies. Read only the relevant project-context sections.

## Procedure

1. Reproduce the required build/check commands locally when possible. Derive pipeline steps from the project rather than inventing commands.
2. Separate dependency setup, checks, build and artifact publication with explicit failure propagation. Scope credentials to the job and avoid exposing them to untrusted changes.
3. Make caches disposable and keyed to relevant inputs. Identify the artifact revision and preserve the tested artifact for release.
4. Validate configuration and exercise representative CI paths where access exists. Check failed gates prevent dependent jobs; report remote runs not observed.

## Deliverable and checks

A pipeline change with validated commands, artifact identity and gate behavior. Local lint is distinct from a successful hosted CI run.

## Composition and boundaries

Use deployment for rollout/rollback, infrastructure for runners/environments and testing for checks. Configuring a publish job does not authorize triggering it. Follow the [shared workflow](../../specs/workflow.md) and its stage budget; skills do not add permission, workers or retry cycles.
