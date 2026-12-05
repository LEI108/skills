# API development before and after the contract

Use the stage relevant to the task. Follow the project's transport client, API methods, response envelope, state owner, language, and development-data conventions; a small feature does not need a new data layer.

## Before backend documentation

Start with the page's known data and interaction needs. Propose the smallest coherent request/response shape and any types the project uses. Keep proposed names and semantics distinguishable from confirmed backend facts; do not widen every field into optional values, aliases, or unions merely because the contract is pending.

Wire the page's API method and consumption path so development data can exercise the intended flow. Keep provisional endpoint names inside the mock/skeleton path; do not issue them as live production calls or claim a mock mutation reached the backend. A missing backend document does not block authorized page development; ask only when a material unknown changes the intended behavior and cannot reasonably remain a marked proposal.

Keep mocks at the existing development/API boundary rather than scattering fake values across display components. Isolate them from production execution through the project's development/test entry or an equivalent development-only selection. Prefer a specific operation with a clear result shape over a universal fetch mock branching on guessed endpoints or fields. Use existing mock facilities; this does not require dependency injection, a mock framework, or a new adapter factory.

Exercise the page behavior relevant to the task, including loading, empty, or failure cases where needed. Label provisional semantics and material gaps in existing task notes or concise comments, not a new document for every field. Page development already authorized to use mocks does not need separate approval for each fixture value.

## Once the contract is available

Compare the proposal with the authoritative endpoint, request fields and locations, response envelope, required/nullable fields, and business error semantics relevant to this feature. Adjust the proposal to the contract instead of retaining all former guesses as permanent compatibility branches.

Keep request and response code close to the established owners:

- Construct parameters from the actual filters or inputs; make contract-required conversions explicit. A named payload is useful when it clarifies a real request, not when it only copies and renames an already clear object.
- Read documented fields directly. Default a nullable field only where its contract and intended UI behavior justify it; a missing required field is not automatically an empty result.
- Add mappings, formatters, or constants for real business semantics, stable shared meaning, or a clearer expression—not a speculative list of alternate field names and formats.
- Perform required runtime validation at the established input boundary. Keep genuine compatibility requirements explicit and bounded; do not repeat broad checks at every layer.
- Use the existing pending/error lifecycle. Preserve real zero and empty results, and distinguish malformed responses from successful emptiness. If documentation and observed responses conflict, surface the mismatch rather than silently guessing.

Where rapid query changes or overlapping requests can overwrite current state, use the project's established stale-response protection. Keep query/reset and retain-or-clear-on-error behavior with their intended owner; do not add concurrency machinery or a new policy where the task has no such risk.

## Complete the cutover

For the changed feature, remove superseded provisional fields, mock imports, development switches, local temporary values, and fallback branches from the production data path when their cutover condition is met. Check affected consumers before removing a formerly shared contract; keep intentionally supported versions and behavior within the agreed migration scope.

Retain deliberate development/test fixtures outside production paths. A valid empty list, zero, or real error must not trigger an undisclosed mock-success fallback. If a backend path remains unavailable, leave that integration explicitly pending without stopping unrelated confirmed work.

The useful distinction is confirmed backend behavior versus a provisional frontend proposal—not a mandatory taxonomy or approval ceremony. Use documentation, confirmed clarification, or observed evidence as appropriate, and report material discrepancies. Actual backend requests and mutations still require the access and authorization appropriate to the task.
