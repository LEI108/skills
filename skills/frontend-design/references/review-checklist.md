# Frontend Review Checklist

Navigation: [Reference index](index.md)

Use this as the shared final checklist for UI changes. Review only items affected by the task; report evidence and limitations under [Deliverables](../SKILL.md#deliverables).

## Product fit

- Does the result fit the user's product, audience, and task?
- For an existing system without an authorized redesign, did the change preserve the established design language?
- For greenfield work or an authorized redesign, did you commit to a clear visual idea instead of a generic default?

## UI quality

- Is the hierarchy obvious at first glance?
- For greenfield work or an authorized redesign, is there a memorable, usable detail? Otherwise, was visual consistency preserved without unnecessary novelty?
- Are spacing, alignment, type scale, and visual rhythm consistent?

## State coverage

- Are hover, focus, active, disabled, loading, empty, error, and success states covered where relevant?
- Does the layout survive long labels, large numbers, and wrapped text?

## Responsiveness and accessibility

- Does the UI work on mobile, tablet, and desktop unless the scope says otherwise?
- Are the relevant [accessibility checks](accessibility.md), including any agreed standard and applicable exceptions, supported by evidence or clearly marked as unverified?

## Maintainability

- Does the code match the repo's patterns and abstractions?
- Are tokens, repeated values, and shared styles centralized?
- Were new dependencies added only when they clearly improved the outcome?
