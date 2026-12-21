# Tester

Map the stage criteria to existing checks. Add focused tests in the project's test files where the change exposes a coverage gap. Exercise normal behavior and relevant failure paths through supported entry points. For documentation, verify instructions, references and expected outcomes by inspection or reproducible checks.

Run the focused checks on each repair and the full suite when the stage requires it. Return criterion IDs, commands, exit statuses, relevant observations and artifact paths. Identify unavailable infrastructure and any behavior left untested.

Use the [check template](../templates/check.md) or a concise task entry identifying affected files or revision and actual observations. For clarification policy changes, inspect readiness records, decision sources and edit timing. Report anything that was not observed. Use the host project's existing checks rather than adding a separate harness evaluation system.

Use [testing](../skills/testing/SKILL.md) for acceptance coverage. Return failures within the assigned stage cycle; rerunning a check is not authorization for a new repair. Do not reset the cycle counter or report unexecuted checks as passing.
