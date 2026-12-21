# Task: <stable task ID>

- Goal and authorizing request: <outcome; session/message or specification source>
- Specifications and criterion IDs: <paths and IDs>
- Workspace / branch: <path and branch, or reason unavailable>
- Starting revision: <Git HEAD, or reason unavailable>
- Initial working-tree changes: <tracked, staged and untracked changes to preserve>
- Model selection: <activity; requested and actual settings; fallback reason if any>

## Mode and skill selection

- Development mode and context: <reference authoritative AGENTS.md entry and project context>
- Selected skills: <names, purpose per criterion, execution dependencies; load only relevant bodies>
- Stage counter: <stage ID, current cycle 1–3, consumed cycles, remaining budget>
- Ownership / handoff: <sole agent or coordinator; assigned role, paths, revision and evidence>

One counter belongs to each stage, including initial implementation. Delegated workers and skills share it; resuming does not reset it. Record increments and failures in checkpoints. Single-agent mode never delegates.

## Understanding before code edits

- Outcome: <observable result>
- Scope: <included and excluded behavior/files>
- Constraints: <compatibility, data, project and delivery constraints>
- Acceptance: <criterion IDs and how each will be checked>
- Assumptions: <minor implementation choices and their basis>
- Consequential decisions and sources: <decision IDs or none; link to human answers>
- Open questions and dependent work: <specific unknowns and blocked scope, or none>
- Readiness: <READY / NEEDS_CLARIFICATION> for <named scope>; <supporting basis>

Clear requirements need no extra approval round. Update this section before dependent edits when requirements or decision sources change. Preserve prior decisions in embedded or linked records using `templates/decision.md`.

## Ordered stages

| Stage ID | Dependencies | Allowed paths | Criteria | Required checks |
| --- | --- | --- | --- | --- |
| <S1> | <none or completed stage IDs> | <paths> | <IDs> | <commands or reproducible inspection> |

## Checkpoints

Append a unique heading after each cycle, amendment, completion or recovery. Never replace a planned or failed entry with a successful one.

### <stage / cycle / date / outcome>

- Change: <criteria, files and reason>
- Revision / affected files: <commit or working-tree files, including relevant new files>
- Model selection: <actual settings or unconfirmed; changes since intake>
- Review: <scope, findings and resolutions>
- Evidence: <check IDs and record/artifact locations, using templates/check.md>
- Handoff: <open findings, remaining cycles and exact next action>
