# Task: Clarification policy for code changes

- Goal: Upgrade the harness so agents ask about unclear developer requirements and leave consequential decisions to humans, with a 95% understanding threshold before code changes.
- Specification: `specs/clarification-policy.md`
- Criteria: AC-1 through AC-4
- Workspace: `/Volumes/Valhalla/Workihola/codex-harness`
- Starting revision: Not recorded

## Ordered stages

1. **S1 — Add policy to shared workflow and role guidance**
   - Depends on: none
   - Allowed paths: `RULES.md`, `specs/workflow.md`, `agents/coordinator.md`, `agents/implementer.md`
   - Criteria: AC-1, AC-2, AC-3
   - Required check: inspect the final guidance for direct, consistent instructions on confidence, clarifying questions, human decisions and waiting on dependent code edits.
2. **S2 — Review and validate documentation links**
   - Depends on: S1 completion checkpoint
   - Allowed paths: read-only repository inspection
   - Criteria: AC-4
   - Required check: verify referenced files exist and inspect the final diff for scope and consistency.

## Checkpoints

### S1 / cycle 1 — Complete

- Date: 2026-12-02
- Outcome: Added clarification requirements to shared rules, workflow and coordinator/implementer briefs.
- Model selection: Coordinator activity; actual model/effort unconfirmed.
- Change: `RULES.md`, `specs/workflow.md`, `agents/coordinator.md`, `agents/implementer.md`; criteria AC-1, AC-2 and AC-3.
- Evidence: Final inspection confirms the 95% threshold is defined operationally, materially different readings trigger a targeted human question, dependent code changes wait for the answer, and independent investigation can continue. `git diff --check` passed (exit 0).
- Handoff: Run S2 link and consistency inspection.

### S2 / cycle 1 — Complete

- Date: 2026-12-02
- Outcome: Documentation review passed.
- Model selection: Review activity; actual model/effort unconfirmed.
- Change: Added this task record and `specs/clarification-policy.md`; criterion AC-4.
- Evidence: All relative Markdown links in changed guidance point to existing repository files; `git diff --check` passed (exit 0); final diff is limited to the clarification policy and its task record.
- Handoff: No open findings; task complete.
