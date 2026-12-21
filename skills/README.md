# Skill catalog and selection

Use this index to select procedures for either mode. Project context supplies stack, commands, constraints and scoped overrides; role briefs supply ownership. Read the selected SKILL.md files explicitly. Native discovery is optional and must be verified in the consuming client.

## Process skills

| Skill | Activation description |
| --- | --- |
| [requirements](requirements/SKILL.md) | Define testable product requirements when outcomes, boundaries or consequential behavior need clarification; not for re-opening settled decisions. |
| [planning](planning/SKILL.md) | Turn agreed requirements into ordered, bounded delivery stages with dependencies and checks; use after requirements are sufficiently clear. |
| [debugging](debugging/SKILL.md) | Investigate a reproducible failure or unexplained regression to establish its cause before repair; skip diagnosis already supported by current evidence. |
| [code-review](code-review/SKILL.md) | Review a scoped implementation diff for specification compliance, regressions and maintainability; findings only, without editing the reviewed code. |
| [verification](verification/SKILL.md) | Validate whether current evidence satisfies every stage criterion before claiming completion; use after implementation and required checks. |
| [testing](testing/SKILL.md) | Design and run checks for acceptance criteria or regression risks across software layers; avoid adding tests that merely mirror implementation. |

## Domain skills

| Skill | Activation description |
| --- | --- |
| [project-scaffolding](project-scaffolding/SKILL.md) | Initialize a new software project or missing application foundation after stack decisions are settled; not for configuring the harness or adding a feature to an established application. |
| [architecture](architecture/SKILL.md) | Design or evaluate component boundaries and consequential technical choices when a change crosses systems or introduces a new subsystem. |
| [ux-accessibility](ux-accessibility/SKILL.md) | Design or validate user flows, interface states and accessibility when the task changes interaction or has a design reference; not for purely server-side edits. |
| [frontend](frontend/SKILL.md) | Implement browser UI components, client state and interactions in an existing frontend; use for rendering or interaction changes, not API-only work. |
| [backend-api](backend-api/SKILL.md) | Implement server behavior and API contracts, including validation, authorization boundaries and failure responses; not for UI-only changes. |
| [database](database/SKILL.md) | Design or change persistent schemas, queries and migrations when data shape or access changes; not for transient UI state. |
| [integrations](integrations/SKILL.md) | Connect external APIs, webhooks or asynchronous services when contracts, retries and failure isolation matter; not for purely internal function calls. |
| [secure-implementation](secure-implementation/SKILL.md) | Apply established secure implementation practices when a task changes authentication, authorization, sensitive data or trust boundaries. |
| [performance](performance/SKILL.md) | Diagnose and improve a measured latency, throughput or resource bottleneck under representative workload; not speculative optimization. |
| [ci-cd](ci-cd/SKILL.md) | Create or change build, test and artifact pipelines with reproducible gates; use for CI configuration, not for executing a production release alone. |
| [infrastructure](infrastructure/SKILL.md) | Configure runtime environments, containers or infrastructure as code when resources, isolation or environment topology change. |
| [deployment](deployment/SKILL.md) | Plan or execute an authorized release with health gates and rollback or forward recovery; not for general CI authoring. |
| [observability](observability/SKILL.md) | Add or use logs, metrics, traces and operational response procedures when service health or incident recovery is in scope. |
| [documentation](documentation/SKILL.md) | Write or update project documentation and maintenance guidance when readers need changed behavior, commands or operational knowledge. |

## Select and compose

1. Map the current task criteria to capabilities. Reuse supported decisions and known causes; avoid restarting analysis already completed.
2. Select the smallest sufficient set, including multiple skills when necessary. Use applicability, not a keyword alone. Record the chosen names, purposes and execution order in the task.
3. Read those skill bodies and only necessary references. Verify tools and inputs before dependent work. Missing applicable skills or tools become explicit gaps in the project matrix.
4. Apply process guidance before domain actions when needed. For example, investigate an unexplained defect before selecting the repair; a known cause can go directly to the affected domain and regression checks.
5. Obey governing instructions and role boundaries. Resolve substantive conflicts before dependent work. A companion suggestion does not recursively activate more skills or override the selected mode.
6. Reassess selection when findings change scope. Multiple skills can be selected together, but dependent actions remain ordered; single-agent mode never spawns workers.

For a persisted form, frontend, backend-api, database and testing may be selected together. For a UI-only spacing correction, frontend may suffice with direct inspection. Add ux-accessibility when interaction/design requirements call for it. For CI caching, select ci-cd; deployment is unnecessary unless release behavior also changes. The required review and validation gates always apply, even when an extra skill body is unnecessary for a trivial activity.

## Customize and maintain

Keep reusable procedures here and project facts in `docs/project-context.md`. Record applicability and tools in `docs/skill-matrix.md`. Add stack-specific references only when the task needs information absent from host docs. Do not pre-load the whole library, install external packs by default or claim coverage from file count alone.

See [source references](references.md) for design provenance and compatibility decisions. Before adapting upstream text, verify its exact revision/license and preserve required attribution. Use the [setup validation scenarios](../docs/setup/validation.md) for metadata, selection and composition checks. Skill presence and static inspection do not establish measured model selection accuracy.
