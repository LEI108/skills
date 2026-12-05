---
name: to-spec
description: Turn an agreed conversation or plan into an actionable local Markdown specification, grounded in repository evidence and explicit about scope, acceptance criteria, and unresolved decisions.
---

# To Spec

Synthesize the agreed outcome into a specification that another developer or agent can use without the conversation history. This is a local documentation workflow, not a new interview or an implementation task.

## Establish the destination and evidence

Read the relevant repository instructions, existing specs, and affected code or skill files. Resolve discoverable facts yourself; distinguish current behavior, confirmed decisions, proposals, and unknowns.

Use the user's requested path, otherwise follow the repository's documentation convention. Within an authorized editing task, update the relevant spec or create one appropriately named Markdown file. Preserve unrelated content and user edits. For a discussion-only request, return a draft rather than writing files.

Reuse settled decisions instead of asking the user to approve them again. Record unresolved choices and their consequences. Ask only when a material contradiction or missing decision prevents a coherent spec; otherwise mark the gap and say whether it blocks implementation.

## Write a usable specification

Cover what the task needs:

- The problem, intended outcome, and relevant current behavior.
- Agreed scope and constraints, with exclusions and deferred work kept distinct.
- The proposed behavior or design, separating confirmed requirements from implementation options.
- Observable acceptance criteria and proportionate validation at existing system boundaries where possible.
- Material open questions, dependencies, or approvals still needed.

Use the repository's language and document conventions. Scale the structure to the task; omit sections that add no useful information.

Explain important trade-offs and abstractions when they help the next implementer. Link existing research, ADRs, glossary terms, or contracts instead of reproducing them. Use diagrams or compact contract examples only when they clarify a real ambiguity. Reference useful repository locations without turning the spec into a file-by-file edit script or freezing an undecided implementation.

Make verification status explicit: acceptance criteria and proposed checks are not completed tests. Do not turn an unverified tool capability, assumed integration, or proposed compatibility target into an established fact. Keep existing tests distinct from tests that may need to be added.

## Check and finish

Check that the spec preserves the agreed scope, links resolve, requirements have observable acceptance conditions, and any implementation-blocking gaps are visible. Return the document path or draft, a brief summary, and relevant open questions or verification limits.

No issue-tracker setup or sibling skill is required. Keep this workflow local; publishing issues or specs to external services is a separate, explicitly authorized task. Writing or approving the spec does not authorize implementation, dependency installation, global configuration changes, delegation, commits, pushes, or releases.
