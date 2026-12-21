---
name: secure-implementation
description: Apply established secure implementation practices when a task changes authentication, authorization, sensitive data or trust boundaries.
---

# Secure Implementation

## Inputs

Data classification, access rules, trust boundaries, existing security libraries and required checks. Read only the relevant project-context sections.

## Procedure

1. Trace who can submit, read or modify each affected resource. Identify validation, ownership and privilege boundaries that the change touches.
2. Use maintained libraries and existing secure defaults for credentials, sessions and encryption. Keep secrets out of repository content and logs.
3. Constrain untrusted input at the appropriate boundary and minimize exposed data. Define denial/error behavior without leaking sensitive details.
4. Verify allowed and denied actions, credential lifecycle and configuration behavior with authorized tests. Record unresolved product access rules before dependent edits.

## Deliverable and checks

A bounded security implementation/review with access-control and data-handling evidence. No custom cryptography or cryptanalytic work is part of this skill.

## Composition and boundaries

Pair with backend-api, integrations or infrastructure where trust boundaries change. Do not turn an unrelated cosmetic edit into a security audit. Follow the [shared workflow](../../specs/workflow.md) and its stage budget; skills do not add permission, workers or retry cycles.
