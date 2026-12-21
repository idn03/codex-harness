# Project context: <project name>

Reference authoritative files instead of duplicating their content. Keep secrets and credentials out of this document. Mark unknowns explicitly; do not fill them by guessing.

- Target root and product purpose: <path, outcome, source>
- Selected mode: see `AGENTS.md` (single source of truth).
- Product specifications and owner: <paths, source of authority>
- Stack and repository layout: <existing manifests/modules, or recorded decision>
- UX/design references and accessibility requirements: <paths or not applicable with reason>
- Data and external integrations: <boundaries, contracts, retention constraints>
- Environments and deployment target: <local/staging/production, or unresolved>
- Branch, merge and release policy: <source>
- Tool/access prerequisites: <available, missing, unverified; no secret values>

## Commands

| Purpose | Command and working directory | Source | Observed result or not run |
| --- | --- | --- | --- |
| Build, test, lint, typecheck or deploy preview | <actual project command> | <manifest/CI/decision> | <exit status/evidence or reason not run> |

## Project-specific overrides

| Default role/skill/policy | Scoped customization | Decision source | Affected checks |
| --- | --- | --- | --- |
| <path> | <only the difference> | <human decision or existing host instruction> | <checks> |

## Outstanding decisions

- <question, dependent work, decision-record path; omit when none>
- Setup task: <memory task path>
- Capability coverage: `docs/skill-matrix.md`.
