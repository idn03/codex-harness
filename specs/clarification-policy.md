# Requirement clarification policy

## Ownership and scope

This policy is part of the default Codex harness. It governs how agents interpret developer requests before changing code. The human developer or product owner retains authority over consequential requirements and product decisions.

## Observable behavior

- **CLAR-1 — Confirm understanding:** Before a code change, identify the requested outcome, scope, constraints and acceptance conditions. The agent must be at least 95% confident that it understands the developer's request as a whole and each consequential requirement.
- **CLAR-2 — Ask when unclear:** If confidence is below that threshold, or two plausible interpretations would lead to materially different code or product behavior, ask a concise, specific clarification question and wait for the human's answer before making dependent code changes.
- **CLAR-3 — Keep consequential decisions human-owned:** Do not silently choose among materially different product behavior, data handling, compatibility, or other consequential outcomes. Present the concrete options and their effects for the human to decide.
- **CLAR-4 — Continue independent work:** While waiting, the agent may inspect relevant files and complete work that does not depend on the unresolved decision. Record the ambiguity and its impact in the task record when one exists.
- **CLAR-5 — Use judgment for minor details:** For low-impact implementation details that do not alter the requested outcome, make a reasonable choice and state the assumption when it helps review.
- **CLAR-6 — Record the basis:** Before dependent code edits, record the requested outcome, included and excluded scope, constraints, acceptance criteria, assumptions and open consequential decisions in the task record. Cite the request, specification or prior human answer supporting consequential requirements. Use the [task template](../templates/task.md), or equivalent fields in the existing task record.
- **CLAR-7 — Preserve decision authority:** Use the [decision template](../templates/decision.md), embedded or linked, to record a question's options, effects, affected criteria and dependent work. Only an explicit human answer can resolve a consequential product choice. Record its source, update the specification as needed and reassess readiness. Reuse an applicable recorded answer; a changed requirement reopens only affected decisions and supersedes, rather than erases, their history.

## Confidence test

The 95% threshold is a decision rule, not a claim of mathematically calibrated probability. Before editing code, the agent must leave a reviewable account of the requested outcome and how each consequential requirement will be met. Missing consequential scope, conflicting constraints, undefined consequential behavior, or materially different plausible readings means the threshold is not met. A confidence number alone does not establish readiness.

Mark understanding as `READY` for a named scope only when the recorded fields are supported and no consequential decision affecting that scope is open. Otherwise mark it `NEEDS_CLARIFICATION`, identify dependent work, and ask the narrow question that resolves the uncertainty. Pending answers and elapsed time cannot make that work ready. Independent work needs its own supported scope. A clear request can be marked ready and implemented immediately without a separate approval round. Minor choices under CLAR-5 do not block readiness.

After clarification, new evidence or a requirement change, update the record and affected criteria before dependent edits. On resume, read existing decision sources before asking again. Review the recorded understanding and actual changes against this policy; a confidence statement alone does not prove compliance.

## Acceptance criteria

- **AC-1:** General working rules direct agents to apply this policy before code edits.
- **AC-2:** The workflow explains what the 95% threshold means operationally and requires waiting for human clarification on dependent changes.
- **AC-3:** Relevant role briefs direct agents to raise unresolved product ambiguity rather than decide it silently.
- **AC-4:** Documentation links and repository consistency are checked after the change.
- **AC-5:** A scoped readiness record and sourced human decisions are available before dependent code edits; clear requests do not trigger blanket confirmation.
- **AC-6:** Review checks for premature dependent edits, invented decisions, unnecessary repeated questions and contradictions with recorded human answers.
