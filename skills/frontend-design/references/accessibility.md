# Accessibility Checklist

Navigation: [Reference index](index.md)
Related: [Motion and Performance](motion-performance.md) | [Frontend Review Checklist](review-checklist.md)

Use this file for any task that ships UI, especially before final handoff.

## Structure and semantics

- Use semantic landmarks and heading order that reflect the content structure.
- Use real buttons for actions and real links for navigation.
- Ensure form controls have labels, hints, and error messaging relationships.

## Keyboard and focus

- Make all interactive elements reachable by keyboard.
- Provide visible focus states with sufficient contrast.
- Ensure dialogs, menus, and popovers manage focus predictably.

## Readability

- Maintain readable color contrast for text, controls, and meaningful UI boundaries.
- Avoid overly small text and overly tight line-height.
- Do not communicate critical meaning by color alone.

## Motion and feedback

- Respect `prefers-reduced-motion`.
- Avoid motion that obscures content or makes tasks harder to complete.
- Ensure loading, success, and error states are understandable in text, not just visual treatment.

## Responsive usability

- Keep touch targets large enough for mobile use.
- Test zoomed and narrow layouts for clipped text and hidden controls.
- Confirm content remains understandable when text wraps or expands.

## When a standard is specified

Use the project's agreed accessibility target. When WCAG 2.2 AA is specified, check the applicable criteria below against the affected UI and record any applicable exceptions. These selected checks are not a complete conformance audit; ordinary tasks do not acquire a new compliance target merely by loading this skill.

| Criterion | What to check |
| --- | --- |
| [Text contrast, SC 1.4.3](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) | At least 4.5:1 for ordinary text and 3:1 for large text as defined by WCAG; apply the linked exceptions for inactive controls, incidental text, and logotypes where relevant. |
| [Target size, SC 2.5.8](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) | At least 24×24 CSS px, or a documented applicable spacing, equivalent-control, inline, user-agent, or essential exception. Do not describe 44×44 as a blanket AA requirement. |
| [Focus visible, SC 2.4.7](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html) | Keyboard operation has a visible indication of the current focus. Evaluate this separately from contrast and obscuration. |
| [Focus not obscured, SC 2.4.11](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html) | Author-created content does not entirely hide the focused component; partial obscuration is not automatically a failure of this minimum criterion. Check the linked notes for user-movable or user-opened content. |

Text ratios are not universal rules for every border or focus indicator; evaluate applicable [non-text contrast requirements](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) separately. Report the criteria actually examined, exceptions, and unverified items under the [delivery evidence requirements](../SKILL.md#deliverables). Passing these selected checks does not establish full WCAG conformance.
