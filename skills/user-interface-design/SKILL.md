---
name: user-interface-design
description: "Design, refine, and review usable interfaces through feature-first layout, hierarchy, information architecture, interaction, and accessibility. Use for screens, components, navigation and findability, UX reviews, spacing, readable type, functional color and themes, forms, states, tables, and dashboards. Work within the agreed visual direction; use visual-design for art direction or a new visual identity. Skip frontend plumbing without a UI concern and software architecture unrelated to interfaces."
---

# User interface design

Start with what users need to find, understand, and do. Define visible behavior
within the agreed design, leaving implementation choices to the code that owns
them.

Load **`visual-design`** (`../visual-design/SKILL.md`) when art direction,
expressive composition, or identity is in scope. Load **`frontend-development`**
(`../frontend-development/SKILL.md`) when building or reviewing implementation.
Use the advertised `SKILL.md` or the fallback relative to this skill. If a
required companion is missing, ask for it and continue independent work.

## Project intent: DESIGN.md

Read the applicable `DESIGN.md` in full before making UI decisions. Check the
repository root, target app or package, `docs/DESIGN.md`, `.design/DESIGN.md`,
and any shared design owner named by project instructions. Apply root and scoped
guidance where each governs.

Follow documented intent over existing component styles and this skill's design
defaults. If there is no document, use established project conventions. Safety,
accessibility, and the limits of user authorization still apply. Explain any
conflict and do not implement the conflicting guidance as written. Leave
unrelated drift and document edits alone unless requested.

## Work through the design

For a focused adjustment or review, use the steps that apply to the affected
task and leave settled decisions alone.

1. **Start with a feature.** Identify the real content, primary task, and useful
   action. Design that surface before inventing navigation, sidebars, or a page
   frame. In an existing app, work within its shell unless changing it is in
   scope.
2. **Try the core task.** If the feature works today, walk through the affected
   interaction when you can. Note where it breaks down and what should stay. For
   new UI, sketch the smallest useful path with representative content. Use
   grayscale when it helps isolate a structural choice; include imagery or type
   when the design depends on it.
3. **Keep the version useful and small.** Include the states the feature needs,
   and design the empty state alongside the populated state. Omit controls for
   functionality that will not work. When building a new feature, try the core
   interaction with realistic content before polishing details or extending the
   pattern to other screens.
4. **Apply a coherent system.** Reuse documented scales and components. Where
   guidance is missing, establish only the tokens needed for this surface.
   Refine hierarchy, grouping, type, color, and elevation where they affect the
   task; load supporting references only for those concerns.
5. **Check the result.** When implementing a change, inspect the rendered
   hierarchy, content, and states at relevant sizes. Rerun the affected task and
   recovery paths, including keyboard use where applicable. Source alone cannot
   verify rendered contrast, layout, or interaction.

## Design defaults

Use these when project intent and the agreed visual direction leave a gap. These
are usability defaults, not a prescribed visual identity.

### Hierarchy and layout

- Give the primary content and action more visual weight than supporting
  content. First reduce competitors; then adjust size, weight, or contrast as
  needed.
- Use labels when they clarify meaning. Omit redundant labels on displayed data;
  retain visible labels for form inputs. Emphasize labels when users scan for
  categories, such as a specification sheet.
- Default to generous space around groups. Use tighter spacing within a group.
  Deliberate density is appropriate for comparing or acting on many records;
  preserve readable text, clear grouping, and usable controls.
- Give elements the width their content needs. Constrain paragraphs to about
  45–75 characters, rather than stretching them to match wide tables or images.
- Start from constrained spacing and sizing scales. Prefer existing tokens to
  introducing one-off values.

### Type, color, and personality

- Use a consistent type scale and a limited set of font families and weights.
  Tune line-height for the font and line length; headings generally need tighter
  leading than body text.
- Define a fixed palette before assigning shades across components. Tune it in
  context rather than deriving new shades independently at each call site.
- Keep font choice, corner radius, color temperature, and copy tone consistent
  with the agreed personality.

### Interaction and language

- Use the user's vocabulary. Name actions by their outcome and keep those names
  consistent across controls, confirmations, and feedback. Errors explain what
  happened and what the user can do next.
- Make recovery part of the feature: decide what work survives failures and
  navigation, how users resume, and which consequential actions need
  confirmation or undo. Choose behavior from risk and reversibility, not a
  universal dialog rule.
- Identify views users need to share, return to, or revisit through browser
  history. Specify what should be restored without choosing a routing mechanism.

### Depth, states, and accessibility

- Use shadows to express elevation, not to decorate every box. Prefer grouping,
  background changes, or restrained depth over unnecessary borders.
- Account for empty, loading, partial success, error, disabled, and interaction
  states when the feature can enter them. Empty states explain what is missing
  and offer a useful action when one exists; not every empty state needs an
  illustration or CTA.
- Preserve semantic structure, visible form labels, keyboard operation, and
  visible focus. Do not rely on color, hover, or motion alone to convey meaning.
- Check actual foreground/background pairs: normal text needs at least 4.5:1;
  large text needs 3:1 (24 CSS px regular or about 18.67 CSS px bold). Required
  visual cues identifying controls and states need 3:1 against adjacent colors.
- Do not de-emphasize pricing, terms, warnings, or cancellation paths in ways
  that obscure important information. Hierarchy must not undermine
  comprehension.

## Supporting references

Read only the references that apply to the task. For interaction and
accessibility, start at the relevant section and follow related states or
controls when they affect the same task.

| Condition                                                                                       | Reference                                                                |
| ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Navigation structure, categories, labels, search/browse, or findability                         | [Information architecture](references/information-architecture.md)       |
| UX audit, task walkthrough, or evidence-based usability critique                                | [UX evaluation](references/ux-evaluation.md)                             |
| Competing content, grouping, width, responsive layout, or density                               | [Hierarchy and layout](references/hierarchy-layout.md)                   |
| Font selection, type scale, alignment, line-height, or text treatment                           | [Typography](references/typography.md)                                   |
| Creating a palette, choosing color roles, or designing dark mode                                | [Color and theming](references/color-theming.md)                         |
| Elevation, images, icons, corner treatment, or visual finish                                    | [Depth, media, and finish](references/depth-media-finish.md)             |
| Action wording, forms, recovery, navigation behavior, gestures, motion, or accessibility checks | [Interaction and accessibility](references/interaction-accessibility.md) |
| Charts, data tables, or dashboard composition                                                   | [Data visualization](references/data-visualization.md)                   |
