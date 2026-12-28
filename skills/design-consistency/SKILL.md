---
name: design-consistency
description: Audit a named app's design for consistency, with particular attention to margins, padding, and borders, and enhance its design system with shared spacing, inset, and border roles. Use when the user asks to audit design consistency, align spacing, padding, or borders, or enhance a design system.
when_to_use: Use for "audit all design elements for consistency", "pay particular attention to margins, padding, and borders", "enhance our design system", or a design-consistency pass on one named app or project.
---

# Design consistency

Audit one named app or project, then enhance its design system so spacing, padding, and borders follow shared roles. Keep the product recognizable. Prefer existing tokens, components, and rules. Do not introduce a second name for the same role.

## When to use

Use this skill when the user wants a design-consistency audit or a spacing, padding, and border pass. Scope to the app they name. If none is named, ask which app or project, then wait.

## Design lens

Read the UI with *The Design of Everyday Things* and *Don't Make Me Think*:

- **Visible structure.** Hierarchy, grouping, and affordances are obvious without a legend.
- **Mapping.** Controls sit near what they affect, and the same role looks the same.
- **Same control looks the same.** A button, field, card, or empty state keeps one look across pages.
- **Related items stay grouped.** Gaps inside a group are tighter than gaps between groups.

## Workflow

1. **Scope.** Confirm the named app or project. In this monorepo that is usually `projects/<app>/`. Read that app's `AGENTS.md` before editing. Stay inside the named scope.

2. **Inventory the current design system.** Find tokens, CSS variables, global CSS, component libraries, shared layout components, and the type and icon setup. Note colours, type, spacing scale, radii, borders, chrome, and shared components. Record what already exists before changing it.

3. **Audit consistency.** Walk every page, shared component, and breakpoint of the scoped app. Pay particular attention to margins, padding, and borders: one-off pixel values, mixed insets for the same role, hairlines that differ for the same surface, empty wells that sit flush when sibling panels are padded. Flag inconsistent CSS variable and token usage, unused styles, and near-duplicate components or rules. Also note grouping, control mapping, and whether the same control looks the same everywhere. Do not restyle vendor or library chrome (for example Spectrum) into a second brand.

4. **Enhance the design system.** Reuse existing components, tokens, and rules where possible instead of adding near-duplicates. Prefer existing tokens over one-off values. Ensure consistent CSS variable and token usage, and do not introduce a second name for the same role. Add shared spacing, inset, and border roles (page inset, panel inset, tile inset, row inset, gap clusters, hairline rules, surface/tile/control radii) only when the inventory shows a real gap. Point CSS Modules and shared components at those roles. Remove unused styles. Keep type, colour, voice, and layout chrome unless the user approves a change. Leave a short note of the roles in the app's `AGENTS.md` when that file already documents the design system.

5. **Consult on typography and icons.** Typography or icon changes that would alter the design system stay out of the code until the user approves them. Present recommendations (what, why, and how it would change the system) and wait. Approved exceptions are only what the user signs off.

6. **Verify.** Run the app's tests and build. Open the app in the browser and exercise the changed screens at desktop and a narrow viewport. Check related routes that share the tokens or components. Hunt for regressions: grouping, overflow, focus rings, empty states, and chrome at both widths.

7. **Open a PR.** Branch from latest `origin/next`, commit, push, and open a ready-for-review PR against `next`. Describe the inventory, the role tokens, unused styles removed, what stayed recognizable, typography and icon recommendations that were not shipped, and how you verified. Do not merge.
