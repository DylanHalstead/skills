---
name: visual-design
description: "Develop, compare, apply, and critique visual direction for websites and app surfaces. Use when establishing or changing art direction, visual identity, or expressive composition; evaluating visual references; or designing a landing page or portfolio with an unresolved visual direction. Also use to read, write, or review a project's DESIGN.md when the document itself is the task. Can explore direction without implementing it. Skip routine usability fixes and implementation work inside an agreed design, and software architecture unrelated to visual work."
---

# Visual design

Develop a visual language that fits the subject, audience, content, and setting.
Make the direction concrete enough to discuss or build.

Load **`user-interface-design`** (`../user-interface-design/SKILL.md`) for
usability, interaction, or accessibility decisions. Load
**`frontend-development`** (`../frontend-development/SKILL.md`) when building or
reviewing implementation. Use the advertised `SKILL.md` or the fallback relative
to this skill. If a required companion is missing, ask for it and continue
independent work.

## Establish what may change

Read project instructions and the applicable `DESIGN.md`. Check the root, target
package, `docs/`, `.design/`, and any named shared design owner. Use root and
scoped guidance where each governs. Follow documented intent; inspect
representative screens, components, and assets to understand the current
identity. Surface conflicts that affect the work. For a task about the document
itself, use [Read, write, and review DESIGN.md](references/design-md.md).

Distinguish the scope from the request:

- **Refine or extend:** preserve the identity and settled composition; resolve
  only what the requested surface needs. A new screen inside a product normally
  inherits its visual system.
- **Expand:** preserve confirmed assets and recognizable traits while proposing
  missing treatments. Show which choices extend the system.
- **Replace:** develop a new visual language only when the user authorizes it.
  Preserve product truth, function, factual copy, and commitments not explicitly
  in scope. Identify proposed departures from documented intent.

Ask when it is unclear whether to preserve or replace the identity. Write or
update `DESIGN.md` only when requested.

## Ground the direction

Inspect supplied material before asking for more. Identify the facts that shape
this surface:

- The subject and its specific mechanism, content, or artifact.
- Who encounters it, where, and what they need to understand or do.
- The real assets, evidence, content ranges, and brand commitments available.
- What remains open, what must stay, and what would make the result
  inappropriate.

Different surfaces of one product can need different expression:

| Visitor's purpose                                       | Design emphasis                                                                            |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Decide and act: a campaign, pricing page, or launch     | Clear proposition, credible evidence, attention, and a meaningful next action              |
| Complete work: an editor, dashboard, or settings screen | Scanability, predictable controls, density suited to the task; identity in precise details |
| Understand: documentation, an article, or a guide       | Reading rhythm, structure, useful wayfinding, and clarity                                  |
| Engage with the work: a portfolio or gallery            | The artifact leads; the surrounding interface supports discovery                           |

Ask only about gaps that change the direction, scope, or assets needed.
Reference sites show possible treatments, not evidence of user outcomes.

## Make a proposal concrete

For an open direction, bring a grounded recommendation and the closest
meaningful alternative when one exists. Compare a real trade-off, such as
artifact-led versus narrative-led composition, rather than recoloring the same
template. Do not manufacture alternatives for a precise brief or settled local
adjustment. Read
[Explore an unsettled composition](references/concept-exploration.md) when the
brief leaves room to change what leads or how the content is organized, and that
choice affects what the visitor notices or does.

Use the smallest useful description, sketch, or representative composition to
make the proposal assessable. Address the choices that distinguish it:

- **Composition:** what leads, the reading or exploration path, the focal point,
  and how sections or states relate. Let different content jobs earn different
  layouts; repeat a pattern when repetition makes comparison easier.
- **Typography:** the character and role of the type, not just a font name. Test
  long and short real headings; distinctive display type need not become the
  face of small controls or body copy.
- **Palette and materials:** what color temperature, contrast, surface
  treatment, and depth express. Keep functional roles and legibility under UI
  guidance.
- **Imagery:** what the media demonstrates, its source, crop, and missing
  assets. Prefer product-specific material to interchangeable stock. Text-led
  work can be complete when text carries the subject.
- **Motion:** what it communicates or lets the visitor experience. Choose
  expression independently of density and layout experimentation; an expressive
  composition can be still. Leave gesture behavior to UI guidance and mechanics
  to frontend guidance.

Use references to explain a transferable principle: what fits, what does not,
and how the current content changes the treatment. Do not copy a competitor's
layout wholesale or reduce direction to labels such as "premium" or "modern."

For example, a ceramics portfolio might lead with close-up material photography,
quiet captions, and a spacious sequence that reveals a collection. A type
specimen portfolio might lead with live text and a compact comparison grid. Both
let the work lead; neither needs the other's imagery, density, or motion. The
medium and browsing task explain the difference, not a universal hero rule.

Explain why the recommendation fits and name its main cost, such as asset
production or loss of familiarity. Distinguish settled decisions from open
questions. Keep direction discussions at proposal scale unless the user asks to
build, produce assets, or save a design note.

## Apply and critique the direction

Use [Critique an existing screen](references/existing-screen-critique.md) when
reviewing emphasis, composition, or product evidence. Decide whether a local
correction is enough or the direction itself needs to change.

Check that the design is specific to this subject: would changing only the name
and accent leave an equally plausible page for a competitor? Verify that the
identity survives narrow layouts, long content, and required states without
hiding essential content. Flag missing assets, permissions, and performance
constraints before promising a treatment.

Label sample content and distinguish illustrations from product captures. Do not
invent testimonials, customer logos, metrics, availability, or screenshots.

For implementation, inspect the rendered target and relevant changed states at
representative sizes. Batch related observations, fix supported defects, and
recheck affected behavior. Stop when the brief and agreed direction hold; do not
churn through variants or unrelated polish. If rendering is unavailable, report
that limit and separate source findings from unverified visual judgments.

For critique, connect each material concern to an observable element, its
effect, and a concrete correction. Distinguish usability failures from aesthetic
trade-offs. Do not score subjective taste as measured quality or treat an agent
walkthrough as user research.
