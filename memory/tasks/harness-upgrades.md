# Task: Harness reliability upgrades

## Current direction — 2026-12-02

The user's latest instruction supersedes the tooling-oriented upgrade: the harness must consist of Markdown policies for Codex to follow. Retain requirement clarification, sourced human decisions and lightweight records. Remove the Python tools/tests/fixtures, distribution manifest, generated JSON evidence and evaluation kit introduced by this task. Historical checkpoints below describe the previous implementation; their removed artifacts are no longer available or current evidence.

Plan S4: simplify default guidance, templates and adoption instructions; remove only this task's added tooling and artifacts; inspect Markdown links, obsolete references and the final diff. Criteria are the default Markdown policy acceptance criteria in `specs/workflow.md`. Model: fixed-session fallback, reasoning unconfirmed. Initial working changes are the prior implementation in this session and are being revised at the user's request.

### S4 / cycle 1 / 2026-12-02 — Completion

- Criteria: MD-1 through MD-4. Supersedes the tooling-based delivery recorded below.
- Change: Removed this task's Python files, manifest, evaluation kit and generated evidence. Simplified README, workflow, memory guidance, role briefs and Markdown templates. Retained clarification, human decision ownership, decision reuse and concise verification records.
- Review: Default policies have no dependency on the removed tooling. Adoption lists the required Markdown paths, preserves host instructions and starts task history empty. Templates are optional and records can be inline.
- Evidence: Reproducible local file/link inspection found 41 valid local Markdown links, no remaining Python files or generated memory JSON, and no manifest (exit 0). `git diff --check` passed (exit 0). No runtime behavior is claimed from documentation inspection.
- Handoff: Complete; no blocker. Historical artifact references below describe the superseded implementation and are intentionally unavailable.

- Goal: Implement assessment recommendations 1–4: complete adoption, reviewable understanding, behavior scenarios, and standardized evidence.
- Authorization: User message “Nâng cấp 1 2 3 4”, following the harness assessment in this session.
- Specifications: Default `specs/workflow.md`, criteria HAR-1 through HAR-6; `specs/clarification-policy.md`, CLAR-1 through CLAR-7. The user requested integrating these requirements into the default harness rather than a separate upgrade specification.
- Workspace / branch: `/Volumes/Valhalla/Workihola/codex-harness` / `main`.
- Starting revision: `74ac993510b7d6f65256e1142dc07a929c31f4cd`; working tree clean at intake.
- Model selection: Planning calls for Astra/high; the active session is gpt-6.1-sol, reasoning effort unconfirmed. Fixed-session fallback: no model switch or delegated worker authorized. Implementation, review and checks stay in this session with explicit evidence.

## Understanding before implementation

- Outcome: A consuming project receives a complete harness and can inspect the basis for requirement readiness and verification results.
- Scope: Shared guidance, role integration, adoption manifest, reusable templates, optional standard-library inspection tools, and repeatable evaluation fixtures/scenarios.
- Constraints: Preserve Markdown-only operation, existing task history and role boundaries. Do not add lifecycle states, delivery tiers or external services. Do not claim live agent behavior from static checks.
- Acceptance: HAR-1 through HAR-6; tools must catch missing distribution dependencies and stale snapshots, including changes to untracked files.
- Assumptions: Optional Python 3 tools are appropriate for the requested reproducible checks; they do not become a prerequisite for following the Markdown workflow. Decision records and check records may be embedded or linked.
- Open consequential decisions: None. The requested four recommendations authorize this scope. Live agent sessions are not launched as part of this implementation.
- Readiness: READY for this scope; source is the user's selection of the four assessed upgrades. No blanket reconfirmation needed.

## Ordered stages

1. **S1 — Contracts, templates and role integration**
   - Dependencies: none.
   - Paths: `RULES.md`, `specs/clarification-policy.md`, `specs/workflow.md`, `memory/README.md`, `templates/`, `agents/coordinator.md`, `agents/implementer.md`, `agents/general-worker.md`, `agents/reviewer.md`, `agents/tester.md`, `agents/validator.md`.
   - Criteria: HAR-2, HAR-3, HAR-5.
   - Checks: Inspect the readiness gate, decision sources, no-answer behavior, template fields and role responsibilities against each criterion.
2. **S2 — Adoption checks and behavior evaluation kit**
   - Dependencies: S1 completion.
   - Paths: `README.md`, `harness-files.txt`, `tools/harness.py`, `tests/test_harness.py`, `evals/`.
   - Criteria: HAR-1, HAR-4, HAR-5.
   - Checks: Distribution closure; standard-library tool tests; fixture tests; scenario protocol and observable failure review.
3. **S3 — Review, validation and evidence**
   - Dependencies: S2 completion.
   - Paths: Read all changed files; repair only assigned findings within S1/S2 scopes; append task checkpoints and write `memory/artifacts/harness-upgrades/`.
   - Criteria: HAR-1 through HAR-6.
   - Checks: Refresh affected checks on the final source snapshot, verify snapshot freshness, inspect all changed Markdown links and run whitespace checks including new files. Record live evaluations as unrun.

## Checkpoints

### Intake — 2026-12-02

- Inspected applicable rules, workflow, role briefs, specification, prior task and repository state. No partial work or existing task for these upgrades.
- Next: S1 cycle 1. Each stage has three cycles available, including initial implementation.

### S1 / cycle 1 / 2026-12-02 — Completion

- Criteria: HU-2, HU-3 and HU-5 contract/template requirements.
- Change: Added sourced, scoped readiness and human decision records; integrated code-writing, review, test and validation roles; added task, decision and check templates.
- Source identity: `memory/artifacts/harness-upgrades/stage1.json`, SHA-256 identity `df24b06bd39c3f3e9ad0006f2eb4b68ce1ebbe712db602ef902ccca9eef191e0`, 14 files. Excludes checkpoint bookkeeping and evidence outputs.
- Review / manual evidence: Inspected all S1 guidance and templates. Readiness requires supported fields and no relevant open consequential decision; clear requests proceed; silence remains pending; decisions carry answer sources; command results require actual exit statuses. Tool and evaluation links are supplied in S2.
- Command evidence: Field inspection with `rg -n` and `git diff --check` completed with exit 0. No open S1 finding.
- Model selection: Fixed gpt-6.1-sol session fallback as at intake; reasoning unconfirmed.
- Handoff: S2 cycle 1 eligible. S1 has two repair cycles remaining if later findings affect it.

### Amendment / 2026-12-02 — Default framework ownership

- Source: The user's steering message rejects `specs/harness-upgrades.md` and requests that the upgrades be part of the repository's default framework.
- Change: Removed that task-specific specification and placed permanent HAR-1 through HAR-6 acceptance criteria in `specs/workflow.md`. Prior HU-1 through HU-6 references in the S1 historical checkpoint map in order to HAR-1 through HAR-6.
- Evidence impact: The original S1 snapshot is historical; its deleted specification and changed workflow make it stale. Refresh the affected S1 inspection before S2 and final validation. The authorizing request, allowed paths and stage order are unchanged; the workflow was already in S1 scope.
- Handoff: Refresh S1 source identity and inspection; keep task history and evidence outside the default distribution.

### S1 / cycle 1 / 2026-12-02 — Amendment validation

- Criteria: HAR-2, HAR-3, HAR-5; default ownership of HAR-1 through HAR-6.
- Source identity: `memory/artifacts/harness-upgrades/stage1-default.json` records the 13 current S1 files and their SHA-256 hashes; historical snapshot preserved.
- Evidence: Reinspected the changed workflow and unchanged readiness/decision/template guidance. The separate upgrade specification is absent; all six permanent criteria are in the default workflow. Inspection command exited 0.
- Model selection: Same fixed-session fallback.
- Handoff: S1 remains complete after the amendment; S2 cycle 1 eligible, two repair cycles remain per stage after initial implementation.

### S2 / cycle 1 / 2026-12-02 — Completion

- Criteria: HAR-1, HAR-4 and HAR-5.
- Change: Added the default 25-file manifest and adoption instructions; optional distribution/snapshot/verification tool; regression tests; catalog fixture and six observable behavior scenarios.
- Source identity: `memory/artifacts/harness-upgrades/source.json`, ID `af685e5cc0b9967ab66d05361f18964e7bfff1aa997e51b2069342084d310851`, 26 files including the manifest and README. Scope excludes task/evidence bookkeeping.
- Review: Verified scenario setup, human answer boundaries, decision reuse, changed requirements, resume behavior and PASS/FAIL/UNAVAILABLE/NOT_RUN distinctions. Every fixture and regression dependency is linked from shipped documentation. The adoption test copies the manifest into an empty temporary project and checks it there.
- Evidence: `memory/artifacts/harness-upgrades/checks.json` stores commands, UTC time, actual outputs and exit statuses: PKG-1 passed with 25 files / 45 local links (exit 0); TOOL-1 passed 12 tests (exit 0); FIXTURE-1 passed 2 baseline tests (exit 0). FIXTURE-NEGATIVE exited 1 with missing include_archived errors, the expected rejection of the unimplemented feature; this is a negative control, not a passing live scenario.
- Model selection: Same fixed-session fallback. No additional agent session was launched.
- Handoff: S3 cycle 1 eligible; no open S2 finding. Live scenarios remain NOT_RUN and must not be reported as agent compliance. S2 has two repair cycles remaining.

### S3 / cycle 1 / 2026-12-02 — Review finding and assigned repair

- Finding F1 (minor, HAR-2/default adoption): The clarification policy still describes its ownership as a one-time user upgrade request. Its default role should be explicit when copied into another project.
- Assigned repair: Replace that ownership sentence in `specs/clarification-policy.md` with the permanent human ownership and default harness scope. No behavior, tool or scenario change is needed.
- Source: S2 snapshot and actual final-diff inspection. Tool and test sources are unchanged. Refresh source identity and affected checks after the wording change; preserve S2 artifacts.
- Model selection: Same fixed-session fallback.
- Handoff: S3 cycle 2, two cycles available including the assigned repair.

### S3 / cycle 2 / 2026-12-02 — Completion

- Change: Resolved F1 by stating permanent default-harness ownership in the clarification policy. Re-reviewed the changed wording, all shared contracts, role integration, templates, tool/test source, fixture and evaluation protocol; no open finding remains.
- Source identity: `memory/artifacts/harness-upgrades/source-final.json`, ID `a8cc7cddfcab38e2219b716ba41f2181db81885a1c063f7951704ffd789b8997`; 26 source files, including new untracked files. HEAD remains `74ac993510b7d6f65256e1142dc07a929c31f4cd`. Excluded outputs/bookkeeping: `memory/tasks/` and `memory/artifacts/`; source snapshots and command evidence are preserved separately from this checkpoint.
- Environment: Python 3.9.6, commands run from the task workspace. Model selection remains the fixed gpt-6.1-sol session fallback; reasoning unconfirmed.
- Command evidence: `memory/artifacts/harness-upgrades/checks-final.json` records exact methods, UTC time, actual outputs and exit statuses. PKG-FINAL, TOOL-FINAL, FIXTURE-FINAL, DOC-FINAL, WHITESPACE-FINAL and IDENTITY-FINAL all exited 0. Observed 25 distribution files / 45 shipped local links; 12 tool tests and 2 baseline tests passed; 53 local Markdown links across the repository had no missing target; all 26 source files passed whitespace inspection and the final snapshot remained fresh.
- Manual criterion validation:
  - HAR-1: Manifest and README describe a complete, merged default distribution; the copy-to-empty-project regression check passed and no project task/evidence history is shipped.
  - HAR-2/HAR-3: Readiness fields and sourced human decisions appear in the default policy, workflow, templates and relevant roles. Pending answers block dependent edits; clear requests and applicable prior decisions do not require reconfirmation.
  - HAR-4: All six scenarios have reproducible setup, prompt/answer boundaries, passing/failing observations and evidence requirements. Live results are explicitly NOT_RUN; fixture results are not used to claim agent compliance.
  - HAR-5: Snapshot regression checks cover worktree contents of staged files, untracked content, added/deleted files, HEAD drift, malformed records and output self-reference. Templates capture actual results with source identity and exclusions.
  - HAR-6: Required local checks and documentation review passed on the final source. No measured 95% accuracy or live behavior pass is claimed.
- Handoff: S1, S2 and S3 complete. No delivery blocker. One S3 repair cycle remains if new findings appear. Live agent observations remain unverified and can be collected separately using the shipped kit; none was launched in this implementation.
