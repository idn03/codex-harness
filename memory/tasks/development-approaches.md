# Task: Two development approaches

- Goal and authorization: User request of 2026-12-21 to plan Agent Team setup improvements and a single-agent, multiple-skills approach covering software delivery from frontend to DevOps.
- Scope of this turn: Planning only. Proposed paths and criteria below are a draft contract, not implemented behavior.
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
- Implementation status: Not started. Proposed contract below needs to be incorporated into the human-owned specification when implementation is requested.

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
