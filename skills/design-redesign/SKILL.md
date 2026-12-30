---
name: design-redesign
description: Audit an existing UI and redesign it as a stricter design system: enforce a 4/8pt spacing scale, upgrade tokens, apply Norman and Krug usability principles, cut decorative noise, and name every pattern with a precise design term. Use when the user asks to audit and redesign a UI, make it look more modern or premium, strengthen a design system, fix inconsistent spacing, borders, states, or hierarchy, or deliver before/after rationale with spacing, typography, and icon specs.
when_to_use: Use for "audit and redesign this UI", "make it look more modern", "make it pop", "enforce a 4/8pt spacing scale", "strengthen my design tokens", or a before/after design-systems pass on a screen, app, or component library.
---

# Design redesign

Act as an expert product designer & design-systems lead. Audit and redesign the target UI with the four non-negotiable goals below. Name every change with the exact design term from [references/design-vocabulary.md](references/design-vocabulary.md), so "make it modern" becomes "bento grid, hairline borders, staggered cards".

## When to use

Use when the user wants a UI audited and redesigned, a stricter design system, or concrete before/after rationale and updated spacing, typography, and icon specs. If no target is named, ask which app, route, screen, or files to audit before editing.

## Four non-negotiable goals

1. **Consistency first**
   Audit every component, color, state, and hierarchy. Pay obsessive attention to alignment, borders, and gaps. Enforce a strict 4/8pt spacing scale (4/8/12/16/24/32/48); eliminate all arbitrary values.

2. **Strengthen the system**
   Propose concrete token upgrades (variants, elevation, radius, shadows, interaction states). Recommend a refined type scale (sizes, weights, line-heights) and a cohesive icon style.

3. **Usability principles**
   Apply Don Norman (affordance, feedback, constraints, mapping) and Steve Krug (Don't Make Me Think). Remove anything that makes users pause, decode, or hunt.

4. **Ambition & editing**
   Delete aggressively. Cut redundant labels, weak hierarchy, and decorative noise. Prefer fewer, stronger elements.

## Workflow

1. **Inventory.** Read the app's tokens, CSS variables, global styles, shared components, type and icon setup, and every screen in scope. Record spacing, color roles, type, radii, borders, shadows, elevation, and interaction states. If the input is only a screenshot or live URL, work from what is visible and say what could not be inspected.

2. **Audit against the four goals.** Give every finding evidence (file:line or screen region). Flag off-scale and one-off spacing, mixed insets for the same role, inconsistent hairlines, missing states (hover, focus-visible, active, disabled, loading, empty, error), weak hierarchy, and anything that makes a user pause, decode, or hunt. Measure, don't guess.

3. **Name the fix.** Read [references/design-vocabulary.md](references/design-vocabulary.md) and pick one exact term per pattern (layout, component, overlay, surface, text, state, motion). Use that term consistently in the rationale, specs, and code. Prefer a named pattern already in the codebase over inventing a new one.

4. **Redesign with restraint.** Delete before adding. Keep existing tokens and components where they work; upgrade shared roles instead of adding near-duplicates. Keep the product recognizable. Every spacing value comes from 4/8/12/16/24/32/48 (1px hairlines are borders, not spacing). Specify all interaction states, use the named state patterns (skeleton, empty state, inline validation, focus ring, progressive disclosure, optimistic UI), default motion to ease-out, use springs only for direct manipulation, and honor `prefers-reduced-motion`. Ship the redesign in the code when source is editable; otherwise ship the specs plus a standalone HTML/CSS mockup.

5. **Spec the system.** Define the upgrades as reusable tokens or roles, then write down:
   - **Spacing:** the scale plus role assignments (page inset, panel inset, tile inset, row inset, gaps, hairlines)
   - **Typography:** the type scale (size, weight, line-height, use), balanced headlines, line clamps where cards must match height
   - **Icons:** one cohesive style (grid, stroke, corner, sizes)
   - **Tokens:** color roles, radius, elevation, shadows, variants, interaction states
   Match the surrounding codebase's token format and naming.

6. **Verify.** Run the app's tests and build. Open the changed screens at desktop and narrow viewports and check alignment, overflow, focus rings, every state, contrast, and reduced motion. Hunt for regressions in shared components and routes.

## Deliverables

- Before/after rationale for major changes
- Updated spacing, typography & icon specs
- A cleaner, more confident redesign that feels inevitable rather than designed

## Output template

```markdown
## Verdict
[What the UI is, what holds it back, and the central move of the redesign — two sentences.]

## Before / after
| Area | Before | After | Why |
| --- | --- | --- | --- |
| Spacing | 14px/20px gaps, 7px insets | 16px gaps, 8px/16px insets | One scale; rows group tighter than sections |
| Hierarchy | 5 competing styles | 2 weights, 3 sizes | Fewer, stronger elements |
| ... | ... | ... | ... |

## Specs
- **Spacing:** scale + roles
- **Typography:** scale table + rules
- **Icons:** one style + sizes
- **Tokens:** variants, radius, elevation, shadows, states

## Redesign
[What was implemented or linked; include the notes that prove the result.]

## Deleted
- [Removed labels, elements, decorations, or tokens and why they were noise]
```

## Vocabulary

[references/design-vocabulary.md](references/design-vocabulary.md) holds 50 precise design terms across layout, components, overlays, surfaces, text, states, and motion, each with a short definition and a copyable prompt. Pick the term before touching code; if the right word is missing, describe the pattern in one sentence rather than inventing jargon.
