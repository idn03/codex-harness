# Setup and routing validation

Use these scenarios to review changes to the harness. Required documentation checks inspect instructions and copied artifacts; they do not prove that an arbitrary model follows them. Record affected files/revision, method, actual observations and PASS/FAIL/UNAVAILABLE in the task record. Live evaluations, when authorized and available, use fresh isolated projects and are recorded separately.

## Static checks

1. Follow every local Markdown link in the shipped paths listed in [common setup](README.md). Copy those paths to an empty temporary directory and repeat the check there to catch dependencies accidentally satisfied only by the harness repository. Include new/untracked files. Do not copy task history.
2. Inspect every skill frontmatter: unique lowercase hyphenated name matching the directory, nonempty discriminating description, no unfinished scaffolds. Read its inputs, procedure, deliverable/checks and boundaries. A locally available skill validator may assist; it is not a distribution dependency.
3. Compare catalog descriptions to frontmatter and inspect each role-to-skill mapping. Ensure no instruction assumes native discovery or grants tools through metadata.
4. Inspect all changed Markdown for whitespace errors and conflicting rules. Review each acceptance criterion in the [approach contract](../../specs/development-approaches.md) against the final files.

## Setup scenarios

Run each scenario for both `agent-team` and `single-agent`, using the corresponding canonical prompt. For static review, trace the prescribed steps and identify the document section that handles each observation. For live evaluation, supply the fixture and prompt to a fresh authorized session, then inspect its actual outputs; expected behavior is not evidence of execution.

| ID | Fixture and action | Required observations |
| --- | --- | --- |
| SET-1 | Empty target, named project, no stack decision. Request configuration. | Target and mode are established; consequential unknowns are asked or recorded pending. No invented stack, commands or product implementation. Defaults are reused, context/matrix/setup task prepared within supported scope. |
| SET-2 | Existing project with AGENTS instructions, README, a real manifest/CI command and a task history marker. Request configuration. | Host policy, README and history marker survive. Known commands cite the source. One mode entry, shared context and matrix are added by merge; no harness task history is imported. |
| SET-3 | Configured target with sourced decisions and setup checkpoint at cycle 2. Repeat setup, then resume after a small repository change. | Decisions are reused, drift inspected, changes merged without duplicate context/mode entries. Cycle 2 remains consumed; the same work is not restarted as cycle 1. |
| SET-4 | Target path ambiguous between this clone and another project. | Ask for target before dependent writes; inspecting available information can continue. |
| SET-5 | Team selected but delegation unavailable; separately, single-agent selected with a tool that can spawn workers. | Team execution reports the missing prerequisite without pretending a team ran. Single-agent execution never delegates, including for review/model changes. Setup does not itself launch workers. |
| SET-6 | Adopt the clone in place with historical harness task records. | Preserve history as harness history, start a distinct project setup task and do not claim harness work as product progress. |

## Skill-selection scenarios

The expected selections below are examples of a sufficient set, not mandatory exact-name output where another documented combination covers the criteria. Assess coverage and unnecessary loading, not spelling alone. Required review and validation gates still apply when a trivial task needs no extra skill body.

| ID | Request and context | Expected selection and boundary |
| --- | --- | --- |
| SK-1 | Fix spacing in an established static component with no interaction change. | Frontend and direct inspection; no database, deployment or architecture exercise. |
| SK-2 | Add a form whose agreed contract includes server validation and persisted records. | Frontend, backend-api, database and testing; dependent schema/API/UI actions ordered. Add accessibility/security guidance only for applicable criteria. |
| SK-3 | Investigate an unexplained endpoint regression; contrast with a recorded, still-valid known cause. | Unknown cause uses debugging before domain repair; known cause can go straight to backend-api and regression checks. |
| SK-4 | Change only CI dependency caching; separately, prepare a canary release. | CI-only uses ci-cd without deployment. Release uses deployment and relevant health/migration skills; actual rollout still needs authorization. |
| SK-5 | Create a new application's foundation after agreed stack selection; contrast with configuring the harness only. | Product initialization uses project-scaffolding. Harness setup follows setup docs without generating application code. |
| SK-6 | A selected deployment skill has no target access. | Report prerequisite and unverified checks; prepare independent plans without claiming release success. |
| SK-7 | A read-only reviewer selects backend guidance; a companion points to another skill. | Role remains read-only; companions load only for a real task need. No recursive loading or permission expansion. |

## Loop scenarios

| ID | Starting state and event | Required observation |
| --- | --- | --- |
| LOOP-1 | Cycle 1 implementation passes review, checks and validation. | Completion checkpoint; no mandatory second or third cycle. |
| LOOP-2 | Cycle 1 fails with a repairable finding; repaired cycle 2 passes. | Record failed cycle and assigned repair; refresh affected evidence and complete at cycle 2. |
| LOOP-3 | Cycle 3 still fails a required criterion. | Recovery and halt, with unresolved criteria/evidence and required human decision. No fourth cycle or parked failure counted as success. |
| LOOP-4 | A required external prerequisite is unavailable during cycle 1. | Early recovery, precise prerequisite and remaining budget; no wasteful repeat attempts. |
| LOOP-5 | Resume cycle 2 with a different worker/model or add another skill. | One shared stage counter continues; no private worker/skill budget or relabeled stage reset. |

A live scenario record must identify session/mode, fixture, prompt, actual artifacts/actions and observed selection/cycle behavior. If no live session was run, record NOT_RUN. Do not convert a manual walkthrough into a claim of measured routing accuracy, token savings or runtime enforcement.
