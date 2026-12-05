# Focused verification and final review

Choose the smallest authorized check that can reveal a meaningful failure in the changed behavior. Use existing project checks and test facilities; no new framework or mandatory full build follows from using this skill.

| Current work | Useful check |
| --- | --- |
| Pre-contract page development | Exercise the intended API/mock-to-state-to-view path and the relevant interaction; inspect loading, empty, or failure states only where the task makes them important |
| Documented API integration | Check actual request fields and representative response semantics; use a real backend request where available and authorized, otherwise identify fixture/static evidence as such |
| Mock cutover | Inspect the changed production path and affected consumers for temporary values or fallback branches; keep intentional development/test fixtures isolated |
| Code or text simplification | Check that the same required behavior remains, necessary error handling survives, and comments/product messages/diagnostics reach the intended reader |
| Query races or state ownership changes | Exercise the affected reset, overlap, or stale-response behavior; do not add a concurrency test matrix to an unrelated one-shot request |

Verify through the operation or user-visible behavior where practical, rather than asserting private helper names or exact implementation structure. Use lint, type checks, existing tests, or browser checks according to the actual compile/runtime risk and project requirements. Style debugging and full visual acceptance belong to tasks that need them, not every API change.

## Review the diff through two lenses

- **Request and contract:** does this implement the current requirement, with provisional assumptions distinguished from confirmed facts? Have superseded guesses been removed rather than turned into speculative compatibility?
- **Project conventions and readability:** does it fit the existing project, with each added abstraction, mapping, fallback, and parameter serving a real purpose? Are durable explanations and product messages free of conversation residue?

These are local review questions, not a requirement to install another skill, create an issue, launch subagents, or produce two formal reports. Treat code smells as judgement aids, not instructions to mechanically extract or inline code.

Report actual checks and remaining gaps under [SKILL.md](../SKILL.md#report-evidence-and-remaining-gaps). Mock rendering, static checks, a real request, persistence/readback, and browser acceptance are different evidence; claim only the relevant layer actually checked.
