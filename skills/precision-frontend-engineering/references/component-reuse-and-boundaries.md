# Reuse and abstraction in API-backed features

Use this reference when a proposed helper, adapter, shared component, or state move changes the shape of the implementation. It is not a general component or route redesign workflow.

## Let a boundary earn its place

Keep the existing API and state owners unless this task justifies changing them. A useful boundary names a real business concept, hides necessary transformation/protocol complexity, or supports genuinely shared behavior. One-off code may still deserve a helper when it makes a non-trivial operation clearer.

Use the deletion test as a judgement aid: imagine inlining a proposed wrapper at its callers. If indirection disappears and no useful behavior or complexity returns, direct code is probably clearer. If callers regain duplicated business rules or protocol handling, the boundary earns its place. An intentional project API boundary can remain valuable even when its current implementation is small.

Prefer the smallest honest interface for the current operation. Add variation points for real requirements, not hypothetical formats or future consumers. Supporting development mocks and real requests is not by itself a reason to introduce a factory or compatibility framework.

## Reuse without rebuilding the page

Inspect an existing method or component before reusing it; preserve its intended contract and make the requested delta. Visual similarity alone is not shared business behavior, and a one-off filter, mapping, or toolbar does not automatically belong in a generic component.

Keep query, pagination, reset, and error-display rules with the owner that can explain their lifecycle. Move only what the current requirement needs. When cleanup removes an abstraction or temporary branch, remove the imports, state, and helpers made orphaned by that change—not unrelated pre-existing code.
