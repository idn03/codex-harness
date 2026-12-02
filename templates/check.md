# Check: <stable check ID>

- Stage, cycle and criterion IDs: <IDs>
- Kind: <command / manual inspection>
- Revision / affected files: <commit or working-tree files, including relevant new files>
- Method: <exact command and working directory, or repeatable inspection/session steps>
- Environment: <runtime or actual agent/model settings; mark unknown settings unconfirmed>
- Expected behavior: <criterion to observe>
- Actual observation: <concise output, message/edit sequence or artifact reference; never copy expectations here>
- Actual exit status: <integer for a command; N/A for a manual check; not run if unexecuted>
- Result: <PASS / FAIL / UNAVAILABLE / NOT_RUN>
- Evidence location and time: <artifact or concise observed output; UTC timestamp>
- Limits and next action: <unobserved behavior, stale evidence, required rerun or none>

Use PASS only after observing the required outcome on the identified source. An unavailable or unexecuted required check leaves its stage incomplete. Refresh checks affected by later changes and preserve earlier results.
