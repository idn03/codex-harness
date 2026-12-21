# Task: Two development approaches

- Goal and authorization: User request of 2026-12-21 to plan Agent Team setup improvements and a single-agent, multiple-skills approach covering software delivery from frontend to DevOps.
- Current scope: Authorized implementation of the plan; see implementation checkpoints below. Earlier planning sections preserve the proposed design and decision history.
- Existing contracts: `specs/workflow.md` MD-1–MD-4; `specs/clarification-policy.md` CLAR-1–CLAR-7.
- Workspace: `/Volumes/Valhalla/Workihola/codex-harness`, branch `main`.
- Starting revision: `0005de7bab14d11decba4d7dfead723b64ba79fb`; initial working tree clean.
- Model selection: Planning requires high-reasoning analysis; active session fallback, exact model/effort unconfirmed. No delegation needed for this planning task.

## Understanding and decisions

- Outcome: A cloned harness can be customized through one initial prompt for either an Agent Team or one agent using multiple skills.
- Constraints: Markdown-only harness; preserve host instructions, project history, clarification gates, evidence requirements and three-cycle recovery budget. No installer, package, runtime scheduler or automatic deployment added.
- Basis: User explicitly requests both approaches and setup documentation. Existing README already permits one session to execute nine roles; role briefs alone do not implement a team or a skill library.
- Assumption: Both approaches share delivery policies and project context. Core skills ship as Markdown; stack-specific instructions are customized during setup. External skills/plugins remain optional.
- Readiness: READY for planning. Exact host stack and deployment target belong to each consuming project's setup, not decisions to invent in this generic plan.
- Implementation status: Authorized in the latest user request; permanent contract is now `specs/development-approaches.md`. Stage outcomes are recorded below.

## Proposed architecture

Keep `agents/` for team responsibilities. Add `skills/<capability>/SKILL.md` for reusable procedures, inputs, outputs and verification. Team members may use the same skills; the single-agent mode performs all required activities sequentially without spawning workers. Role separation is not evidence of independent review when one agent performs all roles.

Proposed documentation:

- `specs/development-approaches.md`: permanent behavior, invariants and acceptance criteria.
- `docs/setup/README.md`: common discovery, customization, verification and resumption procedure.
- `docs/setup/agent-team.md`: team setup and canonical entry prompt.
- `docs/setup/single-agent.md`: single-agent setup and canonical entry prompt.
- `templates/project-context.md`: project purpose, stack, repository layout, commands, environments, delivery constraints and unresolved decisions, each with its source.
- `templates/skill-matrix.md`: required capability, skill path, stack customization, verification, availability and justified non-applicability.
- `skills/README.md`: capability catalog and task-based loading rules.
- `skills/<capability>/SKILL.md`: portable skill instructions, with explicit loading paths when native skill discovery is unavailable.

Update root `AGENTS.md`, `README.md`, shared rules/workflow and relevant role briefs to route to the selected approach. Store one selected mode in consuming-project instructions; preserve current role-based adoption when no migration is requested. Treat repository `skills/` as a portable source library, not proof that a client automatically discovers it.

## Reusable defaults and project customization

User clarification of 2026-12-21: ship a ready-made example team and a broadly reusable skill set to reduce repeated setup work and context costs. Setup should specialize existing defaults rather than generate roles and skills from scratch.

Use three layers: shared delivery policies; reusable team/skill defaults; and concise project-specific context and overrides. Record overrides with their scope and source, preserve host policy, and resolve conflicts before dependent work. Keep project facts in one context document rather than duplicating them in every role and skill.

The default team uses the existing nine role briefs. Its usual delivery path is coordinator → implementer → reviewer/tester → validator, with researcher, general worker, design validator and archivist activated when the task requires them. These are responsibility assignments, not nine continuously running agents. The team guide supplies a ready-to-use role-to-skill mapping, handoff format and sequencing rules. Domain specialization such as frontend, backend or DevOps is applied through skills and project context; separate specialist agents are optional when justified by independent work.

Ship substantive baseline skills for every capability below, with actionable procedures and observable checks rather than empty templates. Each skill stays stack-neutral in its core and reads project-specific commands, conventions and tools from project context. Add stack-specific references only where needed; do not prebuild every possible framework combination.

Keep the startup index short: role/skill name, activation trigger and path. Load only the selected role, relevant skills and necessary references for the current stage. Handoffs carry criteria, concise findings and evidence pointers rather than full transcripts. Reuse recorded project facts and decisions across sessions. These are context-efficiency requirements, not a claim of measured token savings.

## Capability coverage

The proposed baseline contains skills for requirements/product analysis; architecture; UX/accessibility; frontend; backend/API; database/migrations; integrations; testing/QA; secure implementation; performance; CI/CD; infrastructure/environments; deployment/rollback; observability/incident response; and documentation/maintenance.

Each skill defines activation conditions, required context, execution procedure, deliverables, checks and escalation/stop conditions. Setup maps every applicable capability to an available skill and real host tools. For example, static frontend projects may justify database skills as not applicable. A missing applicable capability is a recorded gap, never an unsupported claim of full coverage. Skill instructions alone do not supply tools, credentials or operational access.

## Shared setup procedure

1. Inspect the repository, instructions, specifications, manifests, existing skills and commands. Distinguish adapting the cloned harness in place from merging it into an existing project; ask for the target path if ambiguous.
2. Extract known project facts and ask only consequential missing questions. A project name alone cannot establish stack, requirements or deployment policy. Continue independent documentation work while answers are pending.
3. Record project context, selected approach, decision sources, capability matrix and setup task. Do not invent commands or copy harness task history into the new project's history.
4. Select the shipped default team or skill set, mark applicable capabilities, and write only necessary project customizations. Customize instructions and selected mode documentation; merge existing files without erasing host policy. Repeated setup updates existing records rather than duplicating or overwriting them.
5. Check instruction links, mode consistency, capability coverage, command availability and unresolved prerequisites. Report configured, blocked and unverified areas separately.
6. Provide the next project-development prompt and a resume path. Configuring the harness does not itself authorize implementing the product or deploying it.

Team setup additionally defines coordinator ownership, task handoff fields, allowed write paths, shared-file serialization, review/test responsibilities, integration order and recovery. Use independent worktrees only where the host tooling and task justify them. Confirm runtime delegation availability and authorization before starting a team; report unavailable execution rather than claiming a team ran. Mode selection alone does not require launching workers during setup.

Single-agent setup defines sequential skill selection, bounded context loading, self-review followed by checks, checkpointing and recovery. It must not spawn agents or imply self-review is independent review. Both modes retain the same acceptance gates.

## Team loop and skill selection contract

User refinement of 2026-12-21 requires an explicit maximum-three-cycle loop in the default team workflow and descriptions supporting selection of multiple skills, with GitHub repositories preferred as references.

For each stage, the coordinator owns one shared cycle counter. Cycle 1 includes initial implementation, review, required tests and validation. Failed findings return to the implementer for cycle 2, then cycle 3 if needed; each repair is reviewed and affected checks refreshed before validation. Pass all required gates to complete early. After cycle 3 fails, stop and write recovery with unresolved findings, evidence and the exact decision/prerequisite needed. Stop earlier for an external blocker. Missing evidence is not a pass. All workers receive stage ID, current cycle and remaining budget; changing workers, models, skills or sessions never resets the counter. No nested per-worker or per-skill repair budgets may multiply the stage limit. An exhausted stage needs an explicit recorded human decision before further repair, as required by the existing workflow. The single-agent mode inherits the same limit.

Each skill supplies a concise `name` and `description` in SKILL.md frontmatter. The description states its capability and concrete activation conditions, including boundaries with nearby skills. The body adds required inputs, expected outputs, prerequisites, when not to use it, compatible companion skills and execution dependencies. Companion recommendations are conditional, not automatic recursive loading. Maintain the short catalog from these descriptions without contradictory duplicate guidance.

Selection procedure: map task acceptance criteria to capabilities; select the smallest set covering those needs; read selected skills; verify tools and inputs; record selected skills, their purpose and execution order in the task. Multiple skills may be selected together, while dependent actions remain sequential. In single-agent mode this never creates workers. Reassess the set when scope or findings change; resolve conflicting guidance using host policies and recorded decisions rather than arbitrary skill precedence. Missing essential skills or tools are explicit blockers for dependent work.

Examples for documentation: a UI-only correction selects frontend and testing, adding accessibility only when relevant; a persisted form selects frontend, backend/API, database and testing; a release selects CI/CD and deployment/rollback, adding infrastructure or observability where the release changes them. Scope-specific security requirements add secure-implementation guidance.

Routing checks include positive triggers, near-match negative triggers, multi-skill tasks, overlapping skills, missing prerequisites and resuming with the existing cycle budget. Team-loop scenarios include first-cycle success, repair success, third-cycle exhaustion and early prerequisite failure. Record expected and observed selections separately; static scenario review does not establish measured routing accuracy.

### GitHub references consulted

- [OpenAI skill creator](https://github.com/openai/skills/blob/main/skills/.system/skill-creator/SKILL.md): reference for skill organization, concise context and activation descriptions.
- [Anthropic skill creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md): reference for description-driven activation and evaluating skill behavior with example prompts.

Consulted 2026-12-21. These are design references, not installed dependencies. The multi-skill routing and three-cycle team contract above are this harness's proposed requirements, not claims about upstream guarantees. During implementation, inspect relevant upstream files and licenses, record commit-pinned provenance for adapted material and retain required attribution. Prefer Markdown procedures compatible with this repository; do not import upstream scripts or delegation policies wholesale.

## Proposed acceptance criteria

- DA-1: Both canonical prompts route to a documented setup procedure and produce project-specific context and one explicit selected mode.
- DA-2: Single-agent mode covers each applicable lifecycle capability through a usable skill, loads only relevant instructions and forbids delegation.
- DA-3: Team mode specifies coordination, authorization, runtime prerequisites, ownership, handoff, integration and verification; unavailable delegation is reported explicitly.
- DA-4: Both modes share clarification, evidence, memory and recovery policies without contradicting existing contracts.
- DA-5: Setup preserves host instructions/history, handles missing information and missing skills/tools, supports repeat runs and distinguishes setup from execution/deployment.
- DA-6: Markdown references and copied-file dependencies resolve; adoption needs no harness scripts or packages. Native skill discovery is never assumed without verification.
- DA-7: Reproducible setup scenarios cover a new project, an existing project and interrupted/repeated setup for each mode. Static inspection and actual agent execution are reported separately.

- DA-8: Both approaches ship usable defaults: the existing nine-role team with activation and skill mappings, and substantive baseline skills covering the listed lifecycle capabilities. Ordinary setup reuses these defaults and records only necessary project-specific changes.
- DA-9: A short routing index supports selective loading; shared project facts are not repeated across role/skill files. Scenario inspection demonstrates that an ordinary task does not require loading the entire library. Token savings remain unmeasured unless comparative evidence is collected.

- DA-10: Team handoffs and workflow enforce a shared maximum of three cycles per stage including initial implementation, with no budget reset on delegation/resume and explicit stop/recovery behavior.
- DA-11: Skill metadata and routing support both one-skill and multi-skill selection, task boundaries, prerequisites, composition order and reproducible positive/negative/composition checks.
- DA-12: Adapted GitHub material has verified source revision and license/attribution records; references do not add mandatory executable tooling or override harness policies.

## Ordered implementation stages

| Stage | Dependencies | Allowed paths | Criteria | Required checks |
| --- | --- | --- | --- | --- |
| S1 Contract | None | `specs/development-approaches.md`, this task | DA-1–DA-12 | Inspect scope and compatibility with existing policies; identify consequential unresolved choices before dependent edits |
| S2 Common setup | S1 completion | `docs/setup/README.md`, `templates/project-context.md`, `templates/skill-matrix.md`, this task | DA-1, DA-4, DA-5, DA-8 | Walk through empty and existing project adoption; inspect merge, missing-input and repeat-run rules |
| S3 Agent Team | S2 completion | `docs/setup/agent-team.md`, `agents/`, this task | DA-3, DA-4, DA-8, DA-9, DA-10 | Trace task assignment through handoff, collision handling, integration, review and recovery; inspect missing-runtime path |
| S4 Single agent and skills | S3 completion | `docs/setup/single-agent.md`, `skills/`, this task | DA-2, DA-4, DA-6, DA-8, DA-9, DA-11, DA-12 | Review lifecycle matrix, individual skill contracts, explicit loading and no-delegation paths |
| S5 Routing and validation | S4 completion | `AGENTS.md`, `RULES.md`, `README.md`, `specs/workflow.md`, `docs/setup/`, this task | DA-1–DA-12 | Check local links and whitespace; inspect copied dependency closure; exercise both prompts in isolated sample projects if runtime permits; record unavailable checks as incomplete |

Every implementation stage retains the existing maximum of three cycles and requires a completion checkpoint before its dependent stage begins. Repairs stay within the owning stage's paths; refresh affected evidence after repairs.

## Canonical setup prompts

> Configure and customize this harness to support the development of the [project name] software project using an Agent Team approach.

> Configure and customize this harness to support the development of the [project name] software project using a single-agent approach with multiple skills covering the complete software development lifecycle, from frontend to DevOps.

## Planning checkpoint — 2026-12-21

- Completed: Repository inspection and proposed architecture, setup behavior, capability coverage, ordered stages and acceptance criteria.
- Review: Compared the plan with current README, working rules, workflow, clarification policy and latest relevant historical task direction. Preserves Markdown-only adoption and distinguishes current sequential roles from real team execution.
- Evidence: Read the named local sources; Git inspection returned branch `main`, the revision above and no initial changes, exit 0. Planning artifact is this file only.
- Handoff: Planning complete; S1–S5 remain unstarted. Next action when implementation is requested: draft S1 contract from this plan. No live setup or runtime compliance result is claimed.

### Planning amendment — reusable defaults — 2026-12-21

- Source: User clarification requesting a sample team and a broadly applicable skill set to save future setup time and tokens.
- Change: Added the three-layer customization approach, concrete default team activation, substantive baseline skill requirements, selective loading and criteria DA-8/DA-9. Updated stage coverage; implementation remains unstarted.
- Review/evidence: Inspected the revised plan for default reuse, lifecycle coverage, shared context, on-demand role activation and selective loading. No measured efficiency or executed team behavior is claimed.
- Handoff: Plan updated; S1 remains the next implementation stage when requested.

### Planning amendment — loops and skill routing — 2026-12-21

- Source: User request for max-three-cycle team workflow, descriptions enabling multiple-skill selection and preference for existing GitHub references.
- Change: Added explicit shared stage budget, routing/composition contract, reference sources and DA-10–DA-12; expanded stage coverage.
- Evidence: Re-read existing workflow recovery rules and inspected the two linked GitHub skill-creator pages. Reviewed amendment for consistency with the initial-inclusive three-cycle limit and Markdown-only constraints. Planning only; no skill installation or live routing evaluation performed.
- Handoff: S1 remains next; implement loop scenarios in S3 and skill-selection scenarios in S4, then validate both in S5.

### Planning amendment — additional upstream references — 2026-12-21

- Source: User explicitly requested reviewing `obra/superpowers` and `arjunprabhulal/agent-skills`.
- Research scope: Read both repository landing pages, Superpowers `using-superpowers` and `subagent-driven-development`, and agent-skills `feature-implementation` and `ci-pipelines` pages. This is a targeted review, not an audit of every skill. No external instructions were installed or activated.

| Reference | Proposed use | Adaptation required |
| --- | --- | --- |
| [Superpowers routing](https://github.com/obra/superpowers/blob/main/skills/using-superpowers/SKILL.md) | Choose process guidance before domain implementation guidance when both are needed | Keep task-based selection; do not import its broad 1% activation rule or mandatory invocation before every response |
| [Superpowers team execution](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/SKILL.md) | Bounded task briefs, specification and quality review, durable progress records and final integration review | Retain this harness's shared three-cycle budget, human clarification policy and delegation authorization; do not import later-round escalation, automatic rulings on consequential ambiguities or mandatory scripts |
| [Agent Skills catalog](https://github.com/arjunprabhulal/agent-skills) | Cross-check coverage across diagnosis, building, QA, data, delivery, SRE and documentation | Select relevant procedures; do not copy the entire catalog. Its agent-product lifecycle is optional for projects actually building AI agents, not the generic software lifecycle |
| [Feature implementation](https://github.com/arjunprabhulal/agent-skills/blob/main/skills/build/feature-implementation/SKILL.md) | Descriptions that distinguish existing-project changes from scaffolding and debugging; verifiable completion conditions at each step | Use host conventions and scoped checks; unresolved policy conflicts need sourced decisions rather than choosing whichever code is newer |
| [CI pipelines](https://github.com/arjunprabhulal/agent-skills/blob/main/skills/devops/ci-pipelines/SKILL.md) | Candidate reference for the default CI/CD capability | Inspect full content and project tooling during S4 before adaptation; page access alone does not validate operational suitability |

Plan refinement: organize the skill catalog into process skills (requirements, planning, diagnosis, review, verification) and domain skills (frontend, backend, data, infrastructure and operations). These are catalog groups, not new agent modes. Make systematic debugging explicit in baseline coverage. Route a defect investigation through diagnosis before selecting domain repair skills; use already-established causes without repeating unnecessary investigation. S4 checks must cover both single-domain tasks and process-plus-domain composition.

Integration approach: add source mappings and adaptation notes to `skills/README.md` during S4, with pinned revisions and license checks before reusing text. Keep concise shared procedures and load detailed references on demand. Preserve DA-10's three-cycle stop and DA-11's minimal sufficient skill set in both modes. Superpowers is a workflow reference; Agent Skills is a capability/procedure reference. Neither replaces the repository's governing contract.

Evidence: Source pages inspected through web access on 2026-12-21; the Superpowers directory listing failed, so individual raw skill files were read instead. No runtime evaluation, installation, full license review or token-efficiency measurement performed. Implementation stages remain unstarted; next step remains S1 when implementation is requested.

## Implementation authorization — 2026-12-21

- Source: User requests implementing the agreed plan, including both default approaches, max-three-cycle loop and GitHub-informed skill selection.
- Resume: HEAD is now `1120f3a0617d6d7a013748baa54b5cde41fb978e`, branch `main`, working tree clean. Planning records are committed; no implementation stages have run.
- Readiness: READY for S1–S5 documentation implementation. Outcomes, constraints and DA-1–DA-12 derive from the preceding sourced decisions; no open consequential question. Host-specific stack decisions stay in future consuming-project setup.
- Scope amendment: S5 also owns `templates/task.md` and `memory/README.md` to record mode, selected skills and the shared cycle counter. S4 owns `skills/references.md` for provenance. S5 owns `docs/setup/validation.md` for reproducible documentation scenarios. No runtime tooling is shipped.
- Checks: Required delivery gates are static link/dependency closure, skill metadata validation, reproducible setup/routing/loop scenario inspection, diff review and whitespace inspection. Live agent evaluations are optional observations, explicitly NOT_RUN unless executed; they are not represented as compliance evidence. This defines the planned documentation checks without claiming runtime enforcement from Markdown.
- Model: fixed active-session fallback for implementation/review/validation; exact model settings unconfirmed. No subagents are launched. Review is sequential self-review, not independent review.

### S1 / cycle 1 / 2026-12-21 — Completion

- Change: Added `specs/development-approaches.md`, DA-1–DA-12, from authorized decisions. Readiness and scoped checks recorded above.
- Review/validation: Compared all twelve criteria with the plan and existing MD/CLAR policies. Observed explicit initial-inclusive budget, human decision ownership, Markdown-only adoption, both modes and static/live evidence distinction. No conflicting product decision found.
- Evidence: Reproducible inspection: read specification's Required behavior, Acceptance criteria and Verification boundary beside the plan's contracts and `specs/workflow.md` Gates and recovery. All requested concerns appear; no code or pseudocode in the specification.
- Model: same fixed-session fallback. Handoff: S2 eligible; two repair cycles remain for S1.

### S2 / cycle 1 / 2026-12-21 — Completion

- Change: Common setup guide and project-context/skill-matrix templates (DA-1, DA-4, DA-5, DA-8).
- Review/evidence: Walked an empty target with unknown stack: procedure asks for consequential choices, records unknowns and does independent setup only. Walked existing target with instructions/history: merge rules preserve both, reuse decisions and avoid duplicating context. Repeated/in-place setup explicitly retains history and cycle counts. Templates distinguish skill presence from operational readiness.
- Validation: Required S2 documentation inspection passed. Cross-stage guide/library links are intentionally completed by S3–S5 and checked as a whole in S5.
- Model: same fallback. Handoff: S3 eligible; two S2 repair cycles remain.

### S3 / cycle 1 / 2026-12-21 — Completion

- Change: Team guide and coordinator/implementer/reviewer/tester/validator briefs (DA-3, DA-4, DA-8, DA-9, DA-10).
- Review/evidence: Traced first-cycle pass to completion, repair to next shared cycle, third-cycle failure to recovery, missing prerequisite to early stop, and resume to preserved counter. Guide assigns one owner for shared writes and checks integrated revisions; workers cannot open private budgets. All nine roles have activation and candidate skill mappings. Missing delegation is explicitly blocked without silent fallback.
- Validation: S3 scenario inspection passed; referenced skill paths are S4 deliverables, checked globally in S5. No actual team execution claimed.
- Model: same fallback. Handoff: S4 eligible; two S3 repair cycles remain.

### S4 / cycle 1 / 2026-12-21 — Completion

- Change: Single-agent guide, 20 substantive skills, selection catalog and commit-pinned provenance (DA-2, DA-4, DA-6, DA-8, DA-9, DA-11, DA-12). Added project-scaffolding to cover a new application's foundation explicitly; this implements the agreed full lifecycle scope.
- Checks: Ran the installed skill-creator `scripts/quick_validate.py` against all 20 skill directories, each exit 0. No validator or executable tooling added to the harness.
- Review/evidence: Inspected catalog/body boundaries for UI-only, persisted-form, known-cause repair, unknown-cause failure, CI-only and release requests. Observed narrow selection, process-before-domain order, conditional companions and no recursive loading. Single-agent guide forbids delegation even through skills; missing tools block only dependent work.
- Provenance: GitHub API/raw inspection identified pinned commits and skill-local Apache-2.0 licenses for OpenAI/Anthropic, root MIT licenses for Superpowers/Agent Skills. Initial root-license lookup returned 404 for OpenAI; resolved by inspecting its skill-local license. Original procedures written; no upstream text pack or scripts imported.
- Validation: S4 static/metadata gates passed. Model: same fallback. Handoff: S5 eligible; two S4 repair cycles remain. Live routing not run.

### S5 / cycle 1 / 2026-12-21 — Final review and scenario evidence

- Affected source: All working-tree changes listed by `git status --short`, including new `docs/setup/`, `skills/`, `specs/development-approaches.md` and context/matrix templates. Base revision remains `1120f3a0617d6d7a013748baa54b5cde41fb978e`.
- Review method: Sequential self-review of tracked diff and all newly authored documents against DA-1–DA-12, MD-1–MD-4 and clarification policy. No independent reviewer or live worker is claimed. Skill-creator guidance used for S4 authoring; relevant local role briefs used for implementation, review, testing and validation.
- Adoption check: Temporary empty target populated with the exact common-setup copy list. Python standard-library traversal resolved 115 local Markdown links across 46 shipped Markdown files; no `memory/tasks` copied. Exit 0. Temporary fixture removed automatically. This tests dependency closure, not model-driven merge behavior.
- Repository check: Markdown link traversal found 126 resolvable local links, exit 0. Metadata inspection found 20 unique skill names matching directories, all descriptions matching the catalog, all skill contracts present and no unfinished placeholders, exit 0. Installed skill-creator validator passed all 20 skills (S4 evidence).
- Whitespace: Standard-library inspection covered every Markdown file including untracked additions, exit 0; `git diff --check` exit 0. No runtime tooling was added.

Static scenario walkthroughs used `docs/setup/validation.md` fixtures and traced instructions; observations below are documentation behavior, not live execution:

| Scenarios | Actual inspected observation | Result |
| --- | --- | --- |
| SET-1, both modes | Common setup Discover steps 1–4 require target, selected mode, sourced facts and consequential questions; templates preserve unknowns. Mode guides supply the requested entry prompts. No product implementation authorized by setup. | PASS |
| SET-2, both modes | Reuse the defaults names the complete copy set and explicitly preserves host README, policies and target history. Context command table requires source and actual result; mode is stored once in AGENTS. | PASS |
| SET-3, both modes | Common setup final paragraph reuses decisions, compares drift and preserves consumed cycles. Workflow Gates and recovery requires current-state reconciliation before continuation. | PASS |
| SET-4, SET-6 | Target ambiguity blocks writes; in-place adoption retains historical harness tasks and starts a separate product task. | PASS |
| SET-5 | Team guide gates delegation on authorization/runtime support. Single-agent guide forbids spawning even for review or model selection; workflow repeats the restriction. | PASS |
| SK-1, SK-2 | Catalog explicitly allows frontend-only inspection for spacing and frontend/backend-api/database/testing composition for persisted forms. Descriptions distinguish each boundary; no whole-library load required. | PASS |
| SK-3 | Debugging requires an unexplained failure and supports skipping already-evidenced causes. Routing orders diagnosis before domain repair only where needed. | PASS |
| SK-4, SK-5 | CI and deployment descriptions distinguish configuration from release; scaffolding excludes harness setup and existing-app features. | PASS |
| SK-6, SK-7 | Missing tools are gaps; release preparation is distinct from execution. Team mappings and catalog preserve read-only roles and make companions conditional. | PASS |
| LOOP-1, LOOP-2 | Team loop completes early on passing gates, records failed findings, assigns next shared cycle and refreshes affected checks after repair. | PASS |
| LOOP-3, LOOP-4 | Workflow/team guide require recovery on failed cycle 3 or earlier external blockers; missing required evidence never passes. | PASS |
| LOOP-5 | Workflow, role handoffs, task template and memory guide all preserve the shared counter across workers, models, skills and resume; no nested/reset budget. | PASS |

Criterion validation:

- DA-1/DA-5/DA-7: Setup routes, templates, copy procedure and SET scenarios cover both modes, repeated/resumed setup and preservation. Live setup behavior is NOT_RUN.
- DA-2/DA-8/DA-9/DA-11: Twenty substantive skill contracts, nine-role activation mapping, central project context, explicit loading and SK scenarios cover lifecycle selection/composition. Metadata validates; routing accuracy and token savings are unmeasured.
- DA-3/DA-4/DA-10: Team handoffs, integration ownership, authorization gates and initial-inclusive three-cycle loop match the shared workflow. Single-agent self-review is explicit. LOOP scenarios inspected.
- DA-6: Copied dependency closure and repository links pass; shipped changes contain Markdown only and no native-discovery assumption.
- DA-12: Source mapping pins all four upstream repositories and license files. Only original procedures are shipped; no external scripts or mandatory plugin installations. Source review informed selection, not a claim that all upstream skills were audited.

No blocking documentation finding remains. Required static gates passed on this source; optional live agent evaluations remain NOT_RUN because this turn used one session without delegated execution. These results do not establish runtime enforcement of Markdown policies.

### S5 / cycle 1 / 2026-12-21 — Completion

- Completed S1–S5: Permanent contract, common setup, default team, single-agent library, routing and validation documentation.
- Final validation: All DA-1–DA-12 documentation gates satisfied by the final review/scenario evidence above. `git diff --check` passed after evidence bookkeeping (exit 0). Later edits only updated this task's status/evidence and removed an extra blank line in RULES; no skill or setup behavior changed after the recorded checks.
- Model: same active-session fallback, settings unconfirmed. Review remained sequential self-review.
- Handoff: No required documentation blocker. Two repair cycles remain per stage if new findings arise. Live setup/delegation/selection behavior remains NOT_RUN and no measured token savings are claimed. Changes are left in the working tree; no commit, push, installation or deployment performed.

### S6 plan — approach comparison — 2026-12-21

- Authorization: User requests a comparison table with strengths and trade-offs in `docs/setup/README.md`.
- Scope/readiness: READY for a documentation-only explanation of existing modes; no behavior change or open consequential decision. Preserve all existing working-tree changes from S1–S5.
- Plan: S6 depends on S5 completion; allowed paths are the setup README and this record. Criteria DA-1/DA-4/DA-9: describe both modes accurately without promising measured efficiency. Required checks: inspect table against mode guides/spec and verify local links/whitespace.
- Model: active-session fallback, settings unconfirmed; general-worker activity, no delegation.

### S6 / cycle 1 / 2026-12-21 — Completion

- Change: Added comparison table to `docs/setup/README.md`: working model, strengths, trade-offs, time/token considerations, prerequisites, suitable work, customization and guide links.
- Review: Compared table with the approach contract and mode guides; shared gates, three-cycle limit, authorized team delegation and single-agent self-review remain accurate. Efficiency is explicitly unmeasured.
- Evidence: Local-link/whitespace inspection of the setup README passed (exit 0); `git diff --check` passed (exit 0). No runtime behavior changed.
- Handoff: Complete; no open finding. Existing working-tree changes preserved; no commit created.

### S7 plan — commit grouping — 2026-12-21

- Authorization: User requests exactly three commits: single-agent approach, Agent Team update and guides.
- Scope: Commit the existing reviewed changes without changing behavior. Preserve the preceding committed history. No push requested.
- Ordered groups: (1) approach contract, reusable skills and single-agent mode guide; (2) team guide, role briefs, rules/workflow and shared task-memory fields; (3) entry routing, adoption/comparison/validation guides, setup templates and this task record.
- Dependencies: Groups follow the order above; cross-document references are complete in the combined series. Validate the final series rather than claiming each intermediate commit is a standalone distribution.
- Checks: Inspect staged path lists and whitespace before each commit; inspect final history and working-tree cleanliness. Active-session fallback; no delegation.

### S7 / cycle 1 / 2026-12-21 — Commit preparation validated

- Actual branch: `docs/add-new-development-approach` (current branch supplied by the workspace; earlier main references are historical).
- Created `131de79` for single-agent support/skills and `633fe2d` for team coordination/workflow. Staged path inspection and whitespace checks passed for both (exit 0).
- Final group contains only entry/setup/comparison/validation documentation, setup templates and this record. No implementation behavior changed during grouping; S5/S6 evidence remains applicable.
- Handoff: Commit the final guide group, then verify exactly three new commits and a clean working tree. No push authorized or performed.
