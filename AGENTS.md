Directory ownership

Before adding source, consult docs/DIRECTORY-OWNERSHIP.html. Put behavior and tests with their owning component. Explain new cross-directory dependency directions or exceptions in the PR, and update the closest ownership guidance. Check mechanical boundaries through the existing verification loop and semantic placement in review. This rule does not change any existing security, deployment or device-work approval.

Agent handoffs are structured and selective. Send one compact record with the task and scope, exact revision, change summary, check results (including skipped or not run), blockers, next action and direct evidence links. Use JSON when the receiver can select fields programmatically; use the same field names in plain-text channels. The receiving agent reads the record first and opens only the fields, diffs or receipts needed for its task. Link to evidence rather than copying logs, diffs or discussion. A handoff records scope and approval; it does not grant either.

If a browsable handoff is useful, render HTML from the same record with stable section anchors and direct links. Do not maintain a second handoff by hand. Do not create Markdown content unless the owner requests it. Preserve existing documents and required filenames; an AGENTS.md pointer may be plain text.
