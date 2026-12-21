# Development approaches

## Ownership and scope

The project owner authorizes two reusable configurations: Agent Team and one agent with multiple skills. Both use the shared [workflow](workflow.md), [clarification policy](clarification-policy.md) and project memory. This contract covers Markdown instructions and adoption; it does not supply an agent runtime, install tools or authorize deployment.

## Required behavior

Ship a usable default team and a stack-neutral skill library covering software delivery from requirements through operations. Setup reuses those defaults, records project facts once and customizes only relevant differences. Team members and the single agent use the same library. Responsibilities and skills are distinct: a role defines ownership; a skill defines a procedure.

Setup inspects available project information, preserves host instructions and records the selected mode, source-backed decisions, actual tool prerequisites and capability gaps. Consequential unknowns block dependent changes only. Repeated setup merges updates without discarding existing decisions or resetting history. An unspecified mode preserves existing sequential-role behavior until a mode is selected.

Team execution requires authorized, available delegation. One coordinator owns assignments, shared writes, integration and the stage cycle count. Every stage permits at most three cycles including initial implementation. Repairs refresh review and affected checks. Missing prerequisites stop work early; exhaustion requires recovery and an explicit human decision before more repair. Worker, model, skill and session changes do not reset or multiply the budget.

Single-agent execution performs activities sequentially, may combine several relevant skills and never delegates. Self-review is identified as such. Both modes use identical acceptance and evidence requirements.

Skill descriptions must distinguish activation conditions and nearby alternatives. Selection covers task criteria with the smallest sufficient set. Process skills guide applicable domain skills; dependent actions retain their order. References load only when relevant. Skills do not confer tools, access or permission and cannot override governing instructions.

## Acceptance criteria

- **DA-1:** Both setup entry prompts route to documented procedures and produce project context and one explicit mode.
- **DA-2:** Single-agent mode maps every applicable lifecycle capability to a usable skill, loads selectively and forbids delegation.
- **DA-3:** Team mode defines coordination, authorization, prerequisites, ownership, handoff, integration and verification; unavailable delegation is explicit.
- **DA-4:** Both modes preserve clarification, evidence, memory and recovery contracts.
- **DA-5:** Setup preserves host instructions/history, handles missing inputs/skills/tools, supports repeated and resumed setup, and distinguishes setup from execution or deployment.
- **DA-6:** Copied Markdown dependencies and local links resolve; adoption requires no harness scripts, packages or runtime installation. Native skill discovery is not assumed.
- **DA-7:** Reproducible scenarios cover new, existing and interrupted/repeated setup in both modes. Static observations and live agent results are distinguished.
- **DA-8:** Defaults include all nine existing roles with activation/skill mappings and substantive lifecycle skills; ordinary setup reuses them.
- **DA-9:** A short index enables selective loading and shared project facts remain centralized. Efficiency claims require measurements.
- **DA-10:** One shared counter enforces the initial-inclusive three-cycle stage budget in instructions and handoffs, with early blocking, exhaustion and resume behavior.
- **DA-11:** Metadata and routing support single and multiple skills, boundaries, prerequisites and composition order; checks include positive, negative and composition scenarios.
- **DA-12:** Upstream references record exact revisions and license observations before textual adaptation; retained material receives required attribution. External instructions do not become executable dependencies or override local policy.

## Verification boundary

Documentation delivery requires link/dependency inspection, metadata checks and reproducible scenario walkthroughs against these criteria. Live delegation and model skill-selection evaluations are separate observations; static success cannot establish runtime compliance, measured token savings or quality guarantees. A missing required host-project check still blocks that project's stage under the shared workflow.
