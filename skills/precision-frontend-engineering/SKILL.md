---
name: precision-frontend-engineering
description: Build clear, maintainable frontend API features before and after backend contracts are available. Use for provisional data contracts and development mocks, documented API cutovers, or removing speculative request/response plumbing and conversation-like code or UI text in those flows. Not a general visual-design workflow.
---

# Precision Frontend Engineering

Build production-bound pages while backend APIs evolve, then converge on the confirmed contract. Temporary data does not make the page a throwaway prototype. The goal is direct, readable implementation and text appropriate to its reader, not a new frontend architecture.

## Establish the current task

- Identify whether the task is pre-contract development, documented API integration, or focused cleanup of an existing API-backed feature; do not restart completed stages.
- Inspect the affected code, available contract evidence, and current diff. Respect the requested scope, user-owned work, and authorization; analysis does not authorize implementation or live mutations.
- Start from the project's transport, data/state owners, language, and UI conventions. Preserve intentional contracts, not speculative scaffolding that this task is meant to replace.

## Develop through the appropriate stage

Read the relevant sections of [references/api-contracts-and-mocks.md](references/api-contracts-and-mocks.md):

- **Before backend documentation:** propose the smallest useful data shape, wire the API/call skeleton, and use isolated development mocks to exercise the real page. Distinguish the proposal from backend facts; resolve only material choices that block the affected behavior.
- **Once the contract is available:** reconcile the proposal with the documented request and response, implement the real call, and remove superseded assumptions and temporary production-path scaffolding. Retain intentional isolated development/test fixtures.
- **For existing code cleanup:** trace which contract or business requirement each fallback, mapping, helper, and parameter serves; simplify only the affected path without inventing new compatibility behavior.

## Keep implementation and expression direct

- Express current business requirements and known contract semantics. A check, mapping, formatter, constant, or payload variable earns its place through meaning, necessary complexity, reuse, or readability—not hypothetical future inputs.
- Retain required null/error handling, boundary validation, and real compatibility needs. Resolve unsupported response shapes explicitly rather than masking them with invented values or success-shaped mocks.
- When considering helpers, adapters, or component/state extraction, use [references/component-reuse-and-boundaries.md](references/component-reuse-and-boundaries.md). Treat abstraction heuristics as judgement calls subordinate to project conventions, not automatic refactoring commands.
- Read [references/comments-and-handoff.md](references/comments-and-handoff.md) when writing or changing comments, feature docs, thrown messages, or user-facing feedback. Keep business/technical explanation, product copy, and developer diagnostics distinct; leave conversation history out of these artifacts.

## Verify and finish

Use [references/focused-verification.md](references/focused-verification.md) to check the changed behavior and review it against both the request and project conventions. Do not introduce a test framework, full audit, or new process merely to use this skill.

## Report evidence and remaining gaps

Return the requested result, material unresolved contract decisions, temporary data that remains and its cutover condition, checks actually run, and relevant verification limits. Use the existing task report or notes; no fixed change map or separate contract document is required. Mock rendering does not prove backend integration, and a successful request alone does not prove persistence or visual acceptance.
