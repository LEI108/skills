---
name: frontend-design
description: Build or refine production-grade frontend interfaces with a strong visual point of view and product-level quality. Use when Codex needs to create or improve websites, landing pages, dashboards, web apps, design-heavy components, HTML/CSS layouts, or the styling and beautification of existing UI in React, Vue, or vanilla web stacks. Produce distinctive interfaces while preserving existing design systems when present and enforcing responsiveness, accessibility, maintainability, and performance.
---

This skill helps another Codex produce frontend work that is both visually distinctive and ready to ship. Favor interfaces with a clear point of view, but adapt to the surrounding product instead of forcing novelty where it does not belong.

For implementation tasks, build working frontend code that fits the product, stack, and audience rather than stopping at a mood board.

After classifying the task, use [references/index.md](references/index.md) to select only the references whose conditions apply; do not load the full set by default.

## Classify the task first

First establish the requested stage (analysis, proposal, or implementation) and deliverable (production code, prototype, or one-off artifact). Stay within the authorized stage: analysis and proposals do not authorize code changes. Match implementation depth to the requested deliverable.

Then identify the design mode:

- **Greenfield marketing or editorial work**: Push for stronger visual differentiation and a memorable concept.
- **Greenfield product or application UI**: Balance character with clarity, usability, and information hierarchy.
- **Existing product or design system work**: Preserve the established brand, tokens, component patterns, and interaction language unless the user explicitly asks for a redesign.
- **Shared component work**: Optimize for reuse, API clarity, state coverage, and consistency more than spectacle.

Identify the hard constraints:

- Framework, styling approach, component library, and runtime limits
- Existing tokens, typography, color system, spacing scale, and motion patterns
- Accessibility, localization, responsiveness, and performance requirements

## Read the codebase before inventing

Inspect the relevant files before making stylistic decisions.

- Reuse existing components, tokens, layouts, utilities, and conventions when they already solve the problem.
- Match naming, file structure, state patterns, and framework idioms.
- If the project already has a coherent visual language, evolve it instead of replacing it.
- Introduce a new visual direction only when the task is greenfield or the user explicitly asks for a departure.

## Choose a clear visual direction

For greenfield work or an authorized redesign, commit to one concept instead of averaging safe choices. Otherwise, preserve the established visual direction.

- Define the interface's purpose, audience, tone, and memorable differentiator.
- Choose an aesthetic direction with intent: restrained minimalism, editorial drama, retro-futurism, tactile utility, playful softness, luxe refinement, brutalist rawness, and so on.
- Match the level of visual intensity to the problem. Strong design can be maximal or quiet; the requirement is coherence.
- Make the interface feel designed for this context, not generated from a generic template.

## Design with taste, not defaults

Use these heuristics:

- **Typography**: Prefer distinctive, context-appropriate typography. For greenfield work, avoid overused defaults and pair display and body fonts deliberately. For existing products, preserve the established type system unless change is requested.
- **Color and theme**: Define or reuse CSS variables or tokens. Use dominant colors, intentional contrast, and a disciplined accent strategy instead of flat, evenly distributed palettes.
- **Layout and composition**: Use hierarchy, rhythm, asymmetry, overlap, density, and negative space intentionally. Break the grid only when it strengthens the concept.
- **Backgrounds and detail**: Build atmosphere with gradients, texture, patterns, borders, depth, and lighting when appropriate. Do not default to a flat background unless restraint is the point.
- **Motion**: Use animation to support hierarchy and delight, not to add noise. Favor a few high-impact moments over constant movement. Support `prefers-reduced-motion`.
- **Surprise**: For greenfield work or an authorized redesign, include a context-appropriate detail that makes the work memorable without harming usability. Other tasks, including focused fixes within an existing system, do not require a new memorable detail.

When exploring a new visual direction, avoid generic AI UI patterns:

- overused default font stacks and purple-on-white gradients
- interchangeable card grids and boilerplate hero sections
- random motion with no narrative or hierarchy
- decorative effects that ignore content, product goals, or brand context

## Engineer the codebase, not just the screen

Make the implementation structurally sound, not just visually polished.

- Design folder structure and module boundaries so the codebase scales after the first screen ships.
- Organize business code around features, domains, or surfaces when that improves ownership and changeability; keep shared layers intentional and small.
- Keep file and folder naming consistent, intention-revealing, and aligned with the repo's existing style.
- Extract shared components only when the abstraction is real: repeated use, stable concept, and clear ownership of state, styling, and API.
- Extract utility functions as focused helpers, formatters, parsers, adapters, or domain transforms; do not create a junk-drawer `utils` layer.
- Build a style architecture that distinguishes tokens, resets or base styles, shared utilities, component-scoped styling, and controlled overrides.
- Prefer local clarity over speculative abstraction. Rename, move, or simplify before introducing a new layer.
- Treat performance as a system concern: bundle weight, network cost, rendering work, asset strategy, list size, and caching matter in addition to animation cost.

## Implement product-grade frontend code

Ship real working code.

- Build responsive layouts that work on mobile, tablet, and desktop unless the task explicitly scopes a single viewport.
- Cover interactive and data states: hover, focus, active, disabled, loading, empty, error, success, long content, and short content where relevant.
- Use semantic HTML and accessible structure.
- Keep component APIs clean, predictable, and reusable.
- Prefer composition over duplication.
- Add concise comments only where the reasoning is not obvious.

## Enforce accessibility and usability

Treat these as default requirements, not optional polish.

- Preserve semantic landmarks, headings, labels, and form relationships.
- Ensure keyboard access and visible focus states.
- Maintain readable contrast and text sizing.
- Keep touch targets and spacing usable on smaller devices.
- Respect reduced motion preferences.
- Make status, error, and validation states understandable without relying on color alone.

## Protect performance and maintainability

Do not let aesthetics degrade the product.

- Prefer CSS and native platform features before introducing heavy libraries.
- Use cheap-to-render animation properties when possible, especially `transform` and `opacity`.
- Avoid excessive blur, filters, shadows, and continuous effects that trigger expensive paints.
- Limit font and asset weight.
- Centralize repeated values in tokens, variables, or theme objects.
- Keep styles organized and consistent with the project's conventions.
- Introduce dependencies only when they materially improve the outcome.

## Match the implementation to the stack

Follow the project's existing frontend patterns.

- In React, align with the team's state, styling, and component conventions instead of inventing a parallel architecture.
- In Vue, follow the repo's composition, options, and styling organization.
- In plain HTML, CSS, and JavaScript, prefer clean structure and progressive enhancement.
- When a design system exists, extend it first; only create new primitives when the gap is real.

## Deliverables

Match deliverables to the requested stage:

- Deliver the requested findings, proposal, or implementation. For implementation tasks, provide code that can run or be integrated directly.
- State key assumptions only when they materially affect the result.
- Mention required dependencies, assets, or setup steps only if they are truly needed.
- Choose the smallest checks that address the changed behavior and risk; cover responsiveness, accessibility, performance, and project conventions where relevant.
- Report the checks actually run, their results, and any unverified areas or tool limitations. Distinguish static review and lint/build from runtime checks, visual observation, backend validation, and device-performance measurements; one is not proof of the others.

For UI changes, use the [shared review checklist](references/review-checklist.md) for final checks within the task scope.
