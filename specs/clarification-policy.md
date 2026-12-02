# Requirement clarification policy

## Ownership and scope

This specification is authorized by the user's request to upgrade the Codex harness. It governs how agents interpret developer requests before changing code.

## Observable behavior

- **CLAR-1 — Confirm understanding:** Before a code change, identify the requested outcome, scope, constraints and acceptance conditions. The agent must be at least 95% confident that it understands the developer's request as a whole and each consequential requirement.
- **CLAR-2 — Ask when unclear:** If confidence is below that threshold, or two plausible interpretations would lead to materially different code or product behavior, ask a concise, specific clarification question and wait for the human's answer before making dependent code changes.
- **CLAR-3 — Keep consequential decisions human-owned:** Do not silently choose among materially different product behavior, data handling, compatibility, or other consequential outcomes. Present the concrete options and their effects for the human to decide.
- **CLAR-4 — Continue independent work:** While waiting, the agent may inspect relevant files and complete work that does not depend on the unresolved decision. Record the ambiguity and its impact in the task record when one exists.
- **CLAR-5 — Use judgment for minor details:** For low-impact implementation details that do not alter the requested outcome, make a reasonable choice and state the assumption when it helps review.

## Confidence test

The 95% threshold is a decision rule, not a claim of mathematically calibrated probability. Before editing code, the agent should be able to restate the requested outcome and explain how each consequential requirement will be met. Missing scope, conflicting constraints, undefined consequential behavior, or multiple plausible readings means the threshold is not met. Do not use a broad confirmation request when a targeted question can resolve the uncertainty.

## Acceptance criteria

- **AC-1:** General working rules direct agents to apply this policy before code edits.
- **AC-2:** The workflow explains what the 95% threshold means operationally and requires waiting for human clarification on dependent changes.
- **AC-3:** Relevant role briefs direct agents to raise unresolved product ambiguity rather than decide it silently.
- **AC-4:** Documentation links and repository consistency are checked after the change.
