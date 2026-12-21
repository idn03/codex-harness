# Project memory

Keep memory in the consuming repository. Copy this guide when adopting the harness and start each project's history empty.

## Task records

The coordinator creates `memory/tasks/<task-id>.md` when planning begins, using the [task template](../templates/task.md) or equivalent fields. Choose one stable, descriptive task ID and reuse it across CLI sessions. Begin with the goal, authorizing request, specification path and criteria, branch or workspace, starting revision when available, initial working-tree changes, and ordered stage plan. If Git information is unavailable, record the reason rather than invent a revision.

Record the selected mode by reference to `AGENTS.md`, relevant project context, selected skills and execution dependencies. Track one cycle counter per stage, including initial implementation; all workers share it. Preserve consumed cycles on resume and do not reset them when roles, skills or models change.

Before code edits, record the understanding and readiness fields required by the [clarification policy](../specs/clarification-policy.md). Embed or link a [decision record](../templates/decision.md) for consequential questions. Keep the human answer, its source and superseded decisions so future sessions can reuse or reassess them. Do not store raw conversations or sensitive data; a concise decision and a session/message pointer are enough.

Append an entry after each repair cycle, specification amendment, completion or halt. Give entries unique Markdown headings so later lessons can link directly to them. Record the following details.

| Field | What to keep |
| --- | --- |
| State | Stage ID, cycle number, date, and outcome: amendment, repair, completion or recovery. |
| Change | Affected criteria and files, reason for the revision, and the commit or affected working-tree files. |
| Model selection | Activity, requested model and effort, and any escalation or fallback reason. Record the actual settings when confirmed, or mark them unconfirmed. |
| Evidence | [Check record](../templates/check.md) with criterion, affected files or revision, command and actual exit status or reproducible inspection, observed result, and artifact path when useful. |
| Handoff | Open findings, remaining cycles and the exact next action, or the next eligible stage. |

Write a completion entry only after validation. On interruption, record recovery whenever possible. If a session ends before a checkpoint is written, compare the actual diff to the last entry and reconcile partial work before proceeding.

Keep records concise and proportional. Inline decisions and checks are sufficient; separate template files are optional. On resume, compare the affected files with the last checkpoint and refresh checks whose inputs changed. Use Git context when available.

## Lessons

After successful validation of the whole task, the archivist may add a short entry to `memory/lessons.md`. Include the symptom or decision, verified cause, fix, conditions where it applies, and a link to the supporting checkpoint. Mark obsolete lessons when later evidence changes the guidance. Store decisions that alter required behavior in the specification.

For a fresh session, open the relevant spec and task record first. Search lessons by affected feature or symptom. Keep long logs in the project's artifact store and record enough of the result to remain useful if an artifact expires.
