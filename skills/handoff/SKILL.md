---
name: handoff
description: Compact the current conversation into a handoff document for another agent to pick up.
---

Write a handoff document summarising the current conversation so a fresh agent can continue the work. Save a new, uniquely named file in the user's OS temporary directory (`%TEMP%` on Windows; `$TMPDIR`, else `/tmp` on Unix), not the current workspace, and return its path. Include the current task, settled decisions, relevant branch and commit, uncommitted work, verification limits, next steps, and any approval still needed.

Include a "suggested skills" section naming useful skills and why they apply. Use the next host's skill-loading mechanism or available file paths rather than assuming a `Skill` tool. Suggestions do not install skills or authorize delegation; the next agent must check availability and current instructions.

Do not duplicate content already captured in other artifacts (specs, plans, ADRs, issues, commits, diffs). Reference them by path or URL instead.

Redact any sensitive information, such as API keys, passwords, or personally identifiable information.

If the user passed arguments, treat them as a description of what the next session will focus on and tailor the doc accordingly.
